+++
title = "Building a USB Device in Rust"
date = 2026-12-06
description = "Some modern microcontrollers have built-in hardware USB support. You can use these chips to make your own USB device. Pair that with some general-purpose I/O pins and you can interact with hardware from your computer."
+++

One cool use of microcontrollers is as a bridge between a computer and lower-level hardware. A board like an Arduino or Feather has both general-purpose I/O pins that can work with arbitrary hardware, and USB ports to connect to a computer. Those USB connections aren't just for flashing your code to the microcontroller! If the chip has USB hardware support, it's not that hard to get your own USB communications up and running!

This note covers a simple example where the microcontroller flips an LED on and off, controlled by a Python script on the host. I'll use an ARM Cortex-M0+ ATSAMD21G.

# Project Setup

Let's start with the general [Rust setup](@/notes/rust_on_cortex.md), with **one difference**: we need to enable USB support in our HAL crate, through the `usb` feature.

```sh
cargo add atsamd-hal --features samd21g-rt,usb
cargo add cortex-m --features critical-section-single-core
cargo add cortex-m-rt
cargo add panic-halt
```

We'll also need the [`usb-device` crate](https://docs.rs/usb-device/latest/usb_device/) to handle the USB protocols.

```sh
cargo add usb-device
```

Then, do the usual setup: create the `.cargo/config.toml` and `memory.x` files as before. If you care about binary size – perhaps you plan to add more code or data – change the optimization settings in `Cargo.toml` for a smaller binary.

```toml
[profile.release]
opt-level = "s"
lto = true
```

# USB in Rust

The code will largely match [any simple Rust microcontroller code](@/notes/rust_on_cortex.md), so I'll just highlight the key parts and leave out common parts like imports.

## LEDs

We can take the usual embedded HAL approach to get the LED object.

```rs
let mut dp = Peripherals::take().unwrap();
let pins = Pins::new(dp.port);
let mut led = pins.pa17.into_push_pull_output();
```

We'll use the device peripherals for a couple other things as well...

## Clocks

We'll need to set up the clock to get USB synchronization right.

```rs
let mut clocks = GenericClockController::with_external_32kosc(
    dp.gclk,
    &mut dp.pm,
    &mut dp.sysctrl,
    &mut dp.nvmctrl,
);

let gclk0 = clocks.gclk0();
```

USB, unlike protocols like I2C or SPI, doesn't have a clock line where the host sends its clock signal. Instead, the USB protocol expects each device to keep a fixed frequency, up to some tolerance.

My chip specifically needs a 48MHz clock to do the full-speed version of USB. The full-speed USB is 12Mbit/s, so we're actually oversampling where we read each bit four times.

The oversampling helps us deal with the consequences of using two separate clocks, one on the host and one on the device. If the host's clock is a bit faster, then we could lose a bit if the device only samples once at a slightly slower frequency. Instead, if we take four samples, then the device would see three or five if an error occurred, and can correct without losing data.

Anyways, the clock setup here sets the clock to 48MHz, which is what we'll need.

## The USB Bus

We can now get the USB bus HAL.

```rs
let usb_clock = clocks.usb(&gclk0).unwrap();

let usb_bus = UsbBusAllocator::new(UsbBus::new(
    &usb_clock, // The 48MHz clock
    &mut dp.pm, // Power manager
    pins.pa24,  // D-
    pins.pa25,  // D+
    dp.usb,     // USB controller
));
```

First, we need to connect a clock to the USB components, which gives us `usb_clock`. We'll pass that by reference to our USB bus item, but, interestingly, `UsbBus::new` won't do anything with it. The function just uses Rust to enforce that some clock was connected.

This setup moves three parts of the HAL: the two pins used for USB communication (the D+ and D- lines) and the USB controller on the chip. Once we're doing hardware USB, we wouldn't want some of our other code to start messing with the pins.

The power manager is borrowed, not moved, since other operations may need to access it too (e.g., the clock setup above). Unfortunately, we run the risk that some other code could turn off power to the USB part of the chip without going through `usb_bus`!

## USB Classes

Alright, here's where the core of the USB interface comes in: custom USB classes. We'll need to implement the [`UsbClass` trait](https://docs.rs/usb-device/latest/usb_device/class/trait.UsbClass.html).

For just flipping an LED, we can make it pretty simple: just the interface plus a boolean for the state.

```rs
pub struct USBlink {
    interface: InterfaceNumber,
    pub status: bool,
}
```

The interface number needs to come from the USB bus, so we'll need to use our allocator when creating our class.

```rs
impl USBlink {
    pub fn new<B: UsbBus>(alloc: &UsbBusAllocator<B>) -> Self {
        Self {
            interface: alloc.interface(),
            status: false,
        }
    }
}
```

Now we'll have to implement that trait.

```rs
impl<B: UsbBus> UsbClass<B> for USBlink {
    // USB class stuff
}
```

The first thing we need to do is give our configuration. Since this USB class is so simple, we only need to write the interface and tell the host what it is. `0xFF` means vendor specific, since this is our custom-made class and the host shouldn't use a premade driver. The other two `0x00`s aren't used for vendor-specific interfaces, so we can ignore them.

```rs
fn get_configuration_descriptors(&self, writer: &mut DescriptorWriter) -> Result<(), UsbError> {
    writer.interface(self.interface, 0xFF, 0x00, 0x00)?;
    Ok(())
}
```

The actual communication will come from a _control transfer_, a part of the USB protocol for sending small amounts of data. We're just flipping a switch, so we don't need larger data transfers.

The transfer comes with a request, and the class can do three things:
1. Accept it as handled (`xfer.accept()`).
2. Reject it as incorrect or not accepted (`xfer.reject()`).
3. Ignore it and let some other class handle it.

Here, we're checking for a vendor-specific request type. If we get a request that's not `RequestType::Vendor`, then it's not meant for this USB class. A device can have multiple USB classes, so it's usually important to check. You should check more things – `request.recipient` and `request.index` – but I've kept it simple for this example.

```rs
fn control_out(&mut self, xfer: ControlOut<B>) {
    let request = xfer.request();

    // Would usually check more than just the request type
    if request.request_type != RequestType::Vendor {
        return;
    }

    if request.request == 1u8 {
        self.status = request.value != 0;
        xfer.accept().ok();
    }
}
```

The request number `request.request` lets a class handle multiple different control requests. We'll need this number later when we send it from the host.

When we send the value zero, it means turn off the LED, and any other value will turn it on.

In the setup, we'll create an instance of this class.

```rs
let mut usblink = USBlink::new(&usb_bus);
```

## Building the Device

The final thing we'll do is build the USB device. `usb-device` uses a builder pattern with many options, but the only thing we _have_ to do is set a vendor ID and product ID. The host will use these to determine what the device is, and what it should do with it.

```rs
let mut device = UsbDeviceBuilder::new(&usb_bus, UsbVidPid(0x2026, 0x0001)).build();
```

You should generally be careful about choosing the VID and PID, but this is just a small project, not a widely distributed product. See [pid.codes](https://pid.codes/) for some options they hold open for hobbyist development.

## Polling and the Loop

All we have to do now is poll our USB hardware. We need to pass our USB class in, and its `control_out` method will be called if we have a control transfer. Since that method sets the `status` flag, we can just check that and set the LED accordingly.

```rs
loop {
    device.poll(&mut [&mut usblink]);
    if usblink.status {
        led.set_high().unwrap();
    } else {
        led.set_low().unwrap();
    }
}
```

This approach is a bit overeager, since it sets the LED every poll cycle, even if nothing happened.

# The Host Side

Now that you've got the device listening for a message, we need a way for your computer, the host, to send that message.

Python will work smoothly, using the [PyUSB package](https://github.com/pyusb/pyusb) to find the device and use the USB protocols. You'll also need some backend on your system, like [libusb](https://libusb.info) and proper permissions.

If we have the VID and PID from our USB device builder, we can use them to look up the device from the host with `usb.core.find`. Then, assuming we found the device and it's not `None`, we can toggle the LED using the `ctrl_transfer` method.

```py
import sys
from argparse import ArgumentParser

import usb.core

if __name__ == "__main__":
    parser = ArgumentParser()
    parser.add_argument("flag", choices=["on", "off"])
    args = parser.parse_args()

    device = usb.core.find(idVendor=0x2026, idProduct=0x0001)
    if device is None:
        print("Failed to find device", file=sys.stderr)
        sys.exit(1)

    device.ctrl_transfer(0x41, 1, int(args.flag == "on"), 0)
```

The second argument, `1`, in `device.ctrl_transfer` is the request number we checked for in `control_out`. We could send different types of control transfers and distinguish them using this value.

The only weird magic number here is `0x41`, which is the USB code for a vendor request, meaning the control transfer isn't one matching some standard.

This script is fairly simple, so we can use a [PEP 723](https://peps.python.org/pep-0723/) self-contained script. (Don't worry: you can use `uv` to [manage its dependencies](https://docs.astral.sh/uv/guides/scripts/#creating-a-python-script) easily.)

```py
# /// script
# requires-python = ">=3.13"
# dependencies = [
#     "pyusb>=1.3.1",
# ]
# ///
```

If you run this script, you should see the LED toggle on or off, depending on which argument you pass. Congrats! That's the basics for making a USB device in Rust. Next up are more complicated things like larger data transfers and running nontrivial processing while maintaining the connection.
