+++
title = "Running Rust on Cortex-M Chips"
date = 2026-12-03
description = "This note goes over how to set up a Rust program on a Cortex-M (ARM) microcontroller. These guys are a lot more powerful than the old AVR chips, but aren't too different to get working."
+++

I previously found it pretty easy (and fun) to get Rust running bare metal on [AVR chips](@/notes/rust_on_avr.md) such as the Arduino Uno. However, the AVR architecture is quite old, and has been replaced by ARM chips in [the latest revision](https://store-usa.arduino.cc/products/uno-r4-minima) and in [other boards](https://learn.adafruit.com/adafruit-feather/overview). This newer ARM chips, from the Cortex-M family, is much more powerful than the old ATMega328P, but also more complex.

Fortunately, it's fairly easy to run bare-metal Rust on these chips as well. This note walks through some of the ways to get it up and running.

# Getting Started

Let's start by adding some crates we'll need.

```sh
cargo add atsamd-hal --features samd21g-rt
cargo add cortex-m --features critical-section-single-core
cargo add cortex-m-rt
cargo add panic-halt
```

We'll start with the HAL for this chip, in my case, the ATSAMD21G. The Rust embedded working group provides the general structure in [`embedded-hal`](https://github.com/rust-embedded/embedded-hal), but each chip needs its own implementation. That's why you'll see familiar code but with entirely different crates.

You'll see we both have a `*-hal` crate and some Cortex stuff. The split comes down to the difference between the chip, the ATSAMD21G, and the processor, the Cortex-M0+. The chip contains the processor core _plus_ peripherals like pins, clocks, and the USB interface. However, many other chips use Cortex-M processors, so the common code is in some shared crates (`cortex-m`, `cortex-m-rt`).

For the Cortex-M processor code, we do need to specify that our [critical section](https://docs.rs/critical-section/latest/critical_section/) is the single-core implementation. A critical section is a block of code that runs without being interrupted, and the single-core version just turns off interrupts during the block. However, this approach won't work on multi-core systems, and [the `cortex-m` crate](https://docs.rs/cortex-m/latest/cortex_m/#critical-section-single-core) doesn't know which target we have. For more, see the Rust embedded book's [section on concurrency](https://docs.rust-embedded.org/book/concurrency/).

Finally, the familiar `panic-halt` handler is nice and simple, but you can [write your own](@/notes/custom_panic.md) if you want.

# The Code

The code here will look a lot like [Rust code for the AVR](@/notes/rust_on_avr.md). Just to start:

```rs
#![no_std]
#![no_main]

use panic_halt as _;

#[cortex_m_rt::entry]
fn main() -> ! {
    ...
```

Again, we're in `no_std` and `no_main`, instead using a custom entry from `cortex_m_rt`.

Just like most embedded Rust, we can take device peripherals, get the pins, and make one into an output pin.

```rs
let mut dp = Peripherals::take().unwrap();
let pins = Pins::new(dp.port);
let mut led = pins.pa17.into_push_pull_output();
```

Next, we'll need to get the clocks for timing. I'll use an external one, but you just need some way to get a `Delay` like `with_internal_32kosc`.

```rs
let core = CorePeripherals::take().unwrap();
let mut clocks = GenericClockController::with_external_32kosc(
    dp.gclk,
    &mut dp.pm,
    &mut dp.sysctrl,
    &mut dp.nvmctrl,
);
let mut delay = Delay::new(core.SYST, &mut clocks);
```

Finally, we can just delay and toggle. This loop should look familiar whether it's on the Cortex-M or an AVR-based Arduino.

```rs
loop {
    delay.delay_ms(500u32);
    led.set_high().unwrap();

    delay.delay_ms(500u32);
    led.set_low().unwrap();
}
```

## The Full Code

```rs
#![no_std]
#![no_main]

use panic_halt as _;

use atsamd_hal::{
    clock::GenericClockController,
    delay::Delay,
    gpio::Pins,
    pac::{CorePeripherals, Peripherals},
    prelude::*,
};

#[cortex_m_rt::entry]
fn main() -> ! {
    let mut dp = Peripherals::take().unwrap();
    let pins = Pins::new(dp.port);
    let mut led = pins.pa17.into_push_pull_output();

    let core = CorePeripherals::take().unwrap();
    let mut clocks = GenericClockController::with_external_32kosc(
        dp.gclk,
        &mut dp.pm,
        &mut dp.sysctrl,
        &mut dp.nvmctrl,
    );
    let mut delay = Delay::new(core.SYST, &mut clocks);

    loop {
        delay.delay_ms(500u32);
        led.set_high().unwrap();

        delay.delay_ms(500u32);
        led.set_low().unwrap();
    }
}
```

If we can get this code on our microcontroller, we should see an LED connected to pin A17 flash on and off every second.

# Targeting ARM

If we tried to build this code now, we'd build it for our host architecture. We want to make sure that we're building it for the right chip, which is the [`thumbv6m-none-eabi`](https://doc.rust-lang.org/rustc/platform-support/thumbv6m-none-eabi.html) target for Cortex-M0/M0+/M1 (ARMv6-M is its architecture, and Thumb is an instruction set). You would use a different target for other chips, e.g., `thumbv7em-none-eabi` for Cortex-M4.

Start by making sure you have the right target installed.

```sh
rustup target add thumbv6m-none-eabi
```

Next, we'll have to tell Cargo to use this target with a [`.cargo/config.toml`](https://doc.rust-lang.org/cargo/reference/config.html).

```toml,name=config.toml
[build]
target = "thumbv6m-none-eabi"

[target.thumbv6m-none-eabi]
rustflags = ["-C", "link-arg=-Tlink.x"]
```

As a quick aside, we don't need a nightly `build-std = ["core"]` like for the AVR, since Rust does ship a pre-compiled core library for this target. However, you can add that in if you want to compile it from scratch and shave down the memory profile.

The last thing in the configuration is a code generation flag `link-arg=-Tlink.x` that sets a [linker script named `link.x`](https://github.com/rust-embedded/cortex-m/blob/main/cortex-m-rt/link.x.in). There are usually [linker scripts](https://sourceware.org/binutils/docs/ld.html#Scripts) behind the scenes when you `cargo build`, but we need to tell Rust to use the one provided by `cortex-m-rt`.

## Memory Layouts

The `cortex-m-rt` `link.x` script needs one thing from us: a description of how the memory is laid out. It looks for it in a [file called `memory.x`](https://docs.rs/cortex-m-rt/latest/cortex_m_rt/#memoryx) in the project root directory, and this file [needs two things](https://github.com/rust-embedded/cortex-m/blob/main/memory.x): `FLASH` and `RAM`. For a SAMD21G18 chip, the layout would be:

```ld,name=memory.x
MEMORY
{
  /* Offset by 8KB for the bootloader */
  FLASH (rx)  : ORIGIN = 0x00002000, LENGTH = 0x00040000 - 0x2000
  RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 0x00008000
}
```

It's very important that we leave the 8KB at the front! This memory space is where the bootloader lives, and we don't want to overwrite it! (Not that it would let us.)

Now speaking of the bootloader...

# UF2

Microsoft's USB Flashing Format, [UF2](https://github.com/Microsoft/uf2), is a format for flashing microcontrollers over USB. We can take our binary and load it onto the Cortex like writing a file to a USB drive, except it's not actually a USB drive but a bootloader copying the binary into memory.

If your chip has an appropriate bootloader on it – see [Microsoft's](https://github.com/microsoft/uf2-samdx1), [Adafruit's fork](https://github.com/adafruit/uf2-samdx1) – then it will handle the flashing when receiving a binary through UF2. You'll likely need to put it into the right mode when connected over USB.

## Converting

We can build our binary as usual.

```sh
cargo build --release
```

While the output targets ARM, it's in the ELF format while we need a raw binary! We'll need some `objcopy` to get the binary out. Be careful, the `objcopy` needs to be for the appropriate target; the one on your computer may be for a different architecture.

### GNU Binutils

One option is to use [GNU binutils](https://www.gnu.org/software/binutils/) for the `arm-none-eabi` target. We can just use that `arm-none-eabi-objcopy` directly.

```sh
arm-none-eabi-objcopy \
    -O binary \
    target/thumbv6m-none-eabi/release/rust_on_cortex \
    rust_on_cortex.bin
```

### LLVM-Tools

Another option is to use the `llvm-tools` [component](https://rust-lang.github.io/rustup/concepts/components.html) of the Rust toolchain, which includes a `llvm-objcopy`.

Note that this component is not stable yet. Well, it's available on stable toolchains but still in preview.

```sh
rustup component add llvm-tools
```

You'll need to find it, since Rust won't put it on `PATH`. Once you do, you can use `llvm-objcopy` just like the other binutils.

The Rust embedded working group made a tool, [`cargo-binutils`](https://github.com/rust-embedded/cargo-binutils), that wraps this component and its call to integrate with the cargo workflow: `cargo objcopy`.

### Actually Converting

The final step is to convert to the UF2 file format, which is easy thanks to the `uf2conv.py` [script](https://github.com/microsoft/uf2/blob/master/utils/uf2conv.py) provided by Microsoft. It's a simple Python script that only uses the Python standard library. Make sure you also have [this JSON file](https://github.com/microsoft/uf2/blob/master/utils/uf2families.json) that `uf2conv.py` needs to get the right header.

```sh
python3 uf2conv.py -c -f SAMD21 -o rust_on_cortex.uf2 rust_on_cortex.bin
```

Note that the default load address is our `0x2000`, but if you had a larger bootloader, like on a different chip, you'd need to pass the `-b` flag.

You can now copy `rust_on_cortex.uf2` to the UF2 drive!

Alternatively, you can leave off the `-c` flag and have the script do the copy for you. It [finds the microcontroller](https://github.com/microsoft/uf2/blob/f3f9f1ea052c32d7a15e2633b54ad582d8cc7809/utils/uf2conv.py#L204) by looking for system-appropriate mount points and seeing if they have [an `INFO_UF2.TXT` file](https://github.com/microsoft/uf2/blob/f3f9f1ea052c32d7a15e2633b54ad582d8cc7809/utils/uf2conv.py#L17) in them. Generally faster, but it will flash _all_ UF2 boards attached in bootloading mode, so be careful if you have a bunch of them.

## HF2

There's a related format, the HID Flashing Format ([HF2](https://github.com/microsoft/uf2/blob/master/hf2.md)), that directly transfers the binary without the USB drive abstraction.

You can add this to your cargo build using [`cargo-hf2`](https://github.com/jacobrosenthal/hf2-rs/tree/master), which integrates HF2 into the cargo workflow.

```sh
# Install
cargo install cargo-hf2

# Build and flash
cargo hf2 --release
```

# Board Support Crates

One last thing to consider is a [custom crate](https://github.com/atsamd-rs/atsamd/tree/master/boards) made for your board. You don't need to go into all the depth of the steps I've listed above every time. When you're using a common board, there's probably a crate made for it wrapping everything above and providing names matching what you see on the hardware.
