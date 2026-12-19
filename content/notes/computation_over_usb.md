+++
title = "Advent of Code over USB"
date = 2026-12-18
description = "My challenge for this year's Advent of Code is to solve all the problems on a small microcontroller. Rather than store all inputs in memory, I've set up a USB device to receive and process puzzle inputs. These are my notes on how I got the USB solver working (but no hints for the puzzles!)."
+++

Each year, I like to do Advent of Code with a different limitation. Last year, I challenged myself to [only use polars](@/notes/fun_with_scan_csv.md), which made reading inputs difficult. [This year](https://adventofcode.com/2026), I'm solving all the puzzles on a microcontroller with manual memory management.

The first problem with running puzzles on a microcontroller is that you need to get the puzzle inputs on there somehow, then get the solutions back. I decided to run this over [USB](@/notes/usb_rust.md) where I could specify the puzzle to solve, pipe in an arbitrary input, then get the answer back. No need to store inputs on the device, and I can send as many example inputs as I want to see how things work.

These notes cover how I got that setup working. I'll try to leave off anything that could hint at puzzle solutions!

# Handling Panic!s

Before you get started, I recommend setting up a custom [panic handler](@/notes/custom_panic.md) to tell when your code has crashed. If you use the basic `panic-halt`, then you won't know if the lack of output is because your code panicked or because your code is waiting for more input.

Here's a quick example where I use pin 13 on a board to indicate a problem has occurred. At the top of `main`, I turn the LED off, and in the panic handler, I turn it back on.

```rs
use core::panic::PanicInfo;

// other imports

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    let dp = unsafe { Peripherals::steal() };
    let pins = bsp::Pins::new(dp.port);

    let mut led = pins.d13.into_push_pull_output();
    led.set_high();

    loop {}
}

#[bsp::entry]
fn main() -> ! {
    let mut dp = Peripherals::take().unwrap();
    let pins = bsp::Pins::new(dp.port);
    let mut led = pins.d13.into_push_pull_output();
    led.set_low();

    // The rest of the code
}
```

This code is fully optional and won't run in a successful puzzle solution; however, I find it much easier to work with some error indicator.

# Selecting a Puzzle

The first thing we need to do is tell the microcontroller what puzzle we want to solve. I did this with a control transfer covering two things: the length of the puzzle input (`usize`) and an ID for the puzzle (`u16`) that covers both the day and the part.

```rs
use usb_device::class_prelude::*;

pub struct PuzzleClass<'a, B: UsbBus> {
    interface: InterfaceNumber,
    // ...
    puzzle: Option<(usize, u16)>,
}
```

We'll get to the lifetime and generic later, when we fill in the `...` part.

## Classes and States

Before that, I want to flag that this class _won't_ be representing state, even though it holds `puzzle`.

I don't want to put the puzzle-solving logic into the USB class, since nothing about the USB interface helps solve Advent of Code, and nothing about the puzzles helps the data transfer. Entangling them will just limit us: we can test the solver code locally for easier debugging, but only if it's not linked to anything embedded!

However, the `usb-device` class trait locks us into setting or using fields on the USB class whenever we get the control transfer. `PuzzleClass` needs somewhere to store the puzzle ID.

I'm going to make `PuzzleClass` only store the update to the state, then access it later in the main loop. Rust has the very convenient [`Option::take` method](https://doc.rust-lang.org/std/option/enum.Option.html#method.take), which helps in scenarios like this.

```rs
impl<'a, B: UsbBus> PuzzleClass<'a, B> {
    pub fn take_puzzle(&mut self) -> Option<(usize, u16)> {
        self.puzzle.take()
    }
}
```

The main loop can take the value, setting the puzzle on `PuzzleClass` to `None`.

```rs
device.poll(&mut [&mut interface]);

if let Some((data_length, puzzle_id)) = interface.take_puzzle() {
    state = // the puzzle state
}
```

Since `puzzle` is private, it's only accessible with `take_puzzle`, and `take_puzzle` moves the value out, setting the field to `None`. The state update we got from the USB protocol passes through, and we don't need to worry about multiple places tracking states because of the USB crate.

## Transferring Data

The implementation here uses the control transfer data, `xfer.data()`, to hold the number of puzzle input bytes that I'll send.

I need to reassemble the four bytes into a `u32`, which does take some care. There's two ways (endianness) to transfer a 32-bit number: either you start with the least-significant or the most-significant byte. I'm using the little-endian version here. There's some convention, but you could get away with using the big-endian version just fine, as long as you send the data that way from your host.

```rs
use usb_device::control::RequestType;

impl<'a, B: UsbBus> UsbClass<B> for PuzzleClass<'a, B> {
    fn get_configuration_descriptors(&self, writer: &mut DescriptorWriter) -> Result<(), UsbError> {
        // ...
    }

    fn control_out(&mut self, xfer: ControlOut<B>) {
        let request = xfer.request();

        if request.request_type != RequestType::Vendor {
            return;
        }

        if request.request == 1u8 {
            let data = xfer.data();
            if data.len() != 4 {
                xfer.reject().ok();
                return;
            }

            let data_length = u32::from_le_bytes([data[0], data[1], data[2], data[3]]) as usize;
            self.puzzle = Some((data_length, request.value));
            xfer.accept().ok();
        } else {
            xfer.reject().ok();
        }
    }
}
```

In my [host script](@/notes/usb_rust.md#the-host-side), I need to specify that I want my data length to be encoded little-endian in four bytes with [`int.to_bytes`](https://docs.python.org/3/builtins/stdtypes.html#int.to_bytes). If I had changed the format in `PuzzleClass::control_out`, then I would update `data_length_u32` as well.

```py
puzzle = file.read_bytes()
data_length_u32 = len(puzzle).to_bytes(4, "little")

puzzle_id = ((int(args.day) - 1) << 1) + (1 if args.part == "2" else 0)

device.ctrl_transfer(0x41, 1, puzzle_id, 0, data_length_u32)
```

I've also encoded the puzzle day and part into a number here. You can encode this any way you want, provided you decode it the same way on the microcontroller.

# USB Classes with Bulk Endpoints

I can send over the puzzle ID and the length of the input with a control transfer, but the actual puzzle inputs can be much too large for such a control transfer. Instead, USB has **bulk transfers** for moving large amounts of data.

To use bulk transfers, we need endpoints. I'll use one for the puzzle data coming in, and one for the result data going out. Note that the "in" and "out" code is relative to the host, not the device, so the puzzle endpoint is an `EndpointOut`, while the result endpoint is an `EndpointIn`.

```rs
pub struct PuzzleClass<'a, B: UsbBus> {
    interface: InterfaceNumber,
    pub result_endpoint: EndpointIn<'a, B>,
    pub puzzle_endpoint: EndpointOut<'a, B>,
    puzzle: Option<(usize, u16)>,
}
```

These endpoints are why we had to add the lifetime and the generic earlier. We'll have to create them from the `UsbBusAllocator` object.

```rs
impl<'a, B: UsbBus> PuzzleClass<'a, B> {
    pub fn new(alloc: &'a UsbBusAllocator<B>) -> Self {
        Self {
            interface: alloc.interface(),
            result_endpoint: alloc.bulk(64),
            puzzle_endpoint: alloc.bulk(64),
            puzzle: None,
        }
    }
}
```

The 64 is the maximum packet size that can be used. We'll use this later on the host side.

## Registration

We'll have to register these endpoints in our custom class's configuration descriptors.

```rs
impl<'a, B: UsbBus> UsbClass<B> for PuzzleClass<'a, B> {
    fn get_configuration_descriptors(&self, writer: &mut DescriptorWriter) -> Result<(), UsbError> {
        writer.interface(self.interface, 0xFF, 0x00, 0x00)?;
        writer.endpoint(&self.result_endpoint)?;
        writer.endpoint(&self.puzzle_endpoint)?;
        Ok(())
    }

    // ...
}
```

The host script then has to load the configuration and search for an input and an output endpoint. Since we only have one of each type, we can just take the first endpoint we see.

```py
device.set_configuration()
config = device.get_active_configuration()

puzzle_endpoint = usb.util.find_descriptor(
    config[(0, 0)],
    custom_match=lambda e: (
        usb.util.endpoint_direction(e.bEndpointAddress) == usb.util.ENDPOINT_OUT
    ),
)
answer_endpoint = usb.util.find_descriptor(
    config[(0, 0)],
    custom_match=lambda e: (
        usb.util.endpoint_direction(e.bEndpointAddress) == usb.util.ENDPOINT_IN
    ),
)
```

## Using Endpoints (Host Side)

From the host side, we can just read and write bytes to each endpoint.

```py
puzzle = file.read_bytes()

# Control transfer

puzzle_endpoint.write(puzzle)

answer = bytes(
    answer_endpoint.read(
        answer_endpoint.wMaxPacketSize, # 64
        timeout=8_000,
    )
).decode()
```

I've bumped up the timeout here on `read` to eight seconds. If the host is trying to read bulk data, but doesn't hear anything from the device for the timeout interval, it will crash with a timeout error. A higher timeout just buys the computation some time, in case your microcontroller is slow and the puzzle is hard.

# Solving with Limited Memory

To avoid any spoilers, I'm leaving off most of the actual solving code. I won't share any more than that I use an enum with different puzzle-specific solvers.

```rs
pub enum Solver {
    None,
    // Options for different days
}
```

We do need to talk about the solver object though, since it occupies most of the memory in this program and we're in a memory-constrained environment! We won't use too much memory in the other parts of this program, but remember that an enum takes up the maximum memory of its variants.

With that said, here's the basic interface.

1. We can push bytes we get from the bulk transfer into the solver, which can be useful if you have a streaming algorithm and don't want to store everything.
2. We can also get a solution written into a buffer when we're ready to solve.
3. We can reset the solver to a new puzzle.

```rs
impl Solver {
    pub fn push_chars(&mut self, buf: &[u8]) {
        match self {
            // ...
        }
    }

    pub fn solve(&mut self, buf: &mut [u8]) -> usize {
        match self {
            // ...
        }
    }

    pub fn from_puzzle_id(&mut self, puzzle_id: u16) {
        match puzzle_id {
            // ...
            _ => *self = Solver::None,
        }
    }
}
```

The one key thing here is `from_puzzle_id`. Notice how it's a method on a `Solver` object that sets `*self`, rather than a constructor. I first reached for something like:

```rs
pub fn from_puzzle_id(puzzle_id: u16) -> Self
```

However, that gets into a weird memory quirk: the optimizer can decide whether or not to make two allocations for `Solver`. With the constructor, `from_puzzle_id` can make a `Solver` on its own stack, then the calling function copies it to its own stack. This copy means that we need twice the memory of `Solver` at once! While that wouldn't be a big deal on any computer whose RAM is far larger than the puzzle and whose OS can page, we're on a microcontroller. The solver takes up most of the program's memory footprint, so if we have to copy, then we're wasting almost half of our precious memory.

Instead, we'll allocate the memory once then have the `from_puzzle_id` fill it from a mutable reference. This change should be enough to convince the optimizer to avoid the copy. Though be warned: this is nudging the optimizer, not forcing it, so you can still have wasted memory in your code.

Since safe Rust won't let us have uninitialized variables, we have a `Solver::None` variant when we don't have any puzzle to solve.

# State Management

Now that we've got the base USB communication set up, we need a loop to read puzzle inputs, solve them, and write answers back.

```rs
enum State {
    Waiting,
    Reading { remaining: usize },
    Writing { answer: [u8; 20], length: usize },
}
```

Note that the solver isn't part of the `Reading` state. In a memory-rich environment, we would keep the solver there, since it only matters for that state. However, once we put it in an enum, we need to worry about copying memory all over again. I skip that by keeping the solver outside, and only accessing it in the `Reading` state.

With this, the flow is fairly simple:
 * Until we get the control transfer telling us a puzzle, we wait.
 * Once we get a puzzle, we read the puzzle endpoint until the specified number of bytes have been received.
 * Once all the bytes have been received, run the solver and generate output text.
 * Write that text on the result endpoint.

Here's what that looks like in the main loop.

```rs
let mut buf = [0u8; 64];
let mut state = State::Waiting;
let mut solver = Solver::None;
loop {
    device.poll(&mut [&mut interface]);

    if let Some((data_length, puzzle_id)) = interface.take_puzzle() {
        solver.from_puzzle_id(puzzle_id);
        if matches!(solver, Solver::None) {
            state = State::Waiting;
        } else {
            state = State::Reading {
                remaining: data_length,
            };
        }
    }

    match &mut state {
        State::Waiting => {}
        State::Reading { remaining } => {
            if let Ok(n) = interface.puzzle_endpoint.read(&mut buf) {
                solver.push_chars(&buf[..n]);

                if *remaining > n {
                    *remaining = *remaining - n;
                } else {
                    let mut answer = [0u8; 20];
                    let length = solver.solve(&mut answer);
                    state = State::Writing { answer, length };
                    solver = Solver::None;
                }
            }
        }
        State::Writing { answer, length } => {
            if interface.result_endpoint.write(&answer[..*length]) != Err(UsbError::WouldBlock)
            {
                state = State::Waiting;
            }
        }
    };
}
```

See how we track the state in two places, updating both `state` and `solver` when we move into and out of `State::Reading`. The code is awkward, but if you run into a puzzle that requires more than half your chip's memory, you'll be glad you had it!
