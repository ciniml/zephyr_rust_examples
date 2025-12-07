---
marp: true
theme: default
size: 16:9
paginate: true
headingDivider: 2
header: Trying Rust on Zephyr
footer: (C) 2025 Kenta Ida
---

# Trying Rust on Zephyr

<!--
_class: lead
_paginate: false
_header: ""
-->

<style>
img[alt~="center"] {
  display: block;
  margin: 0 auto;
}
</style>

## About Me

![bg right:25% width:6cm](./fuga_300px.png)

* Kenta Ida
* Firmware development for ESP32-based smart home devices
    * ECHONET Lite, Matter, etc.
* Zephyr experience: About 1 month in total?
    * Briefly worked with Nordic and NXP environments
* 技術書典 18 (Spring 2025): Published a book on Rust with Zephyr

## Rust Support in Zephyr

* Support added in Zephyr 4.1.0 (released March 8, 2025)
* **zephyr-lang-rust** module provides Rust support
    * Updated version in Zephyr 4.2.0

## Contents of zephyr-lang-rust

* **zephyr-sys**: Low-level bindings for calling Zephyr C APIs from Rust
* **zephyr**: Wrapper library providing higher-level, safer Rust APIs
* **zephyr-build**: Utilities to support the build process

## Current Rust Support Status

### What You Can Do

* Use basic Zephyr kernel features from Rust (task management, synchronization primitives, timers, etc.)
* Output messages with printk function or use Zephyr's logging system via the `log` crate
* Control GPIO

## Current Rust Support Status

### Limitations

* Only a small subset of Zephyr APIs have binding implementations
* Some advanced features and MCU-specific features outside Zephyr require additional bindings

## What I Tried

### Target Board

* Seeed XIAO nRF52840 Sense
    * Nordic nRF52840 + accelerometer sensor

### Development Environment

* nRF Connect SDK 3.1.0 (Nordic's official development environment)
    * Zephyr 4.1.0 + Nordic's modifications
* Ubuntu 24.04 LTS

## Enabling Rust Support Module

* nRF Connect SDK manages Zephyr modules using a whitelist approach
    * Specified in manifest's `name-allowlist`
* Rust support is not included in the whitelist, so it cannot be added by default
* -> Modify nRF Connect SDK's manifest

## Manifest Modification Location

* `~/ncs/v3.1.0/nrf/west.yml` (nrfutil sdk-manager's default directory)
* Add `zephyr-lang-rust` to the list in manifest/projects\[zephyr\]/import/name-allowlist

<style scoped>
pre {
  font-size: 0.8em;
  line-height: 1;
}
</style>

```yaml
manifest:
...
  projects:
    - name: zephyr
      repo-path: sdk-zephyr
      revision: b1c76998edb2252cc10bb911ca7a9973972d1888
      import:
...
        name-allowlist:
          - percepio
...
          - zcbor
          - zephyr-lang-rust    // Add at line 113
          - zscilib
```

## Enabling Rust Support Module (Again)

* After modifying the manifest, enable the Rust support module

```bash
west config manifest.project-filter +zephyr-lang-rust
west update
```

* Downloads the `zephyr-lang-rust` module
  * `~/ncs/v3.1.0/modules/lang/rust`


# Hello from Rust

Hello World from Rust

## Project Structure

* Typical Zephyr project + Rust source

```run
├── build.rs              -- Build script
├── Cargo.toml            -- Rust project definition
├── CMakeLists.txt        -- Zephyr project
├── prj.conf              -- Zephyr project configuration
├── src
│   └── lib.rs            -- Rust source
├── sysbuild.conf
└── xiao_nrf52840.overlay -- Device Tree Overlay for XIAO nRF52840
```

## Build Script build.rs

* Same as the zephyr-lang-rust sample code
    * Required build processing to reference Device Tree definitions from the Rust side

```rust
fn main() {
    zephyr_build::dt_cfgs();
}
```

## Cargo.toml

* Add `zephyr-build` to `[build-dependencies]`
* Add `zephyr` to regular dependencies
* Change `crate-type` to `staticlib`

<style scoped>
pre {
  font-size: 0.7em;
  line-height: 1;
}
</style>

```toml
[package]
name = "rustapp"
version = "0.1.0"
edition = "2021"
description = "The description of my app"
license = "Apache-2.0 or MIT"

[lib]
crate-type = ["staticlib"]

[dependencies]
zephyr = "0.1.0"
log = "0.4.22"

[build-dependencies]
zephyr-build = "0.1.0"
```

## src/lib.rs (1/3)

* Modified from the blinky sample
* Output messages with `zephyr::printk!`, `zephyr::printkln!`
* Call `zephyr::set_logger()` to enable use of the `log` crate

```rust
#![no_std]
#![allow(unexpected_cfgs)]
use log::{info, warn};
use zephyr::raw::GPIO_OUTPUT_ACTIVE;
use zephyr::time::{sleep, Duration};
#[no_mangle]
extern "C" fn rust_main() {
    unsafe {
        zephyr::set_logger().unwrap();
    }
    zephyr::printkln!("[printk] Hello world from Rust on {}", zephyr::kconfig::CONFIG_BOARD);
    info!("Hello world from Rust on {}", zephyr::kconfig::CONFIG_BOARD);
    warn!("Starting blinky");
    do_blink();
}
```

## src/lib.rs (2/3)

* `zephyr::devicetree` - Modules corresponding to device tree definitions are defined
  * XIAO nRF52840's board definition has LED alias definitions for `led0` and `led1`
    * Can be referenced via `zephyr::devicetree::aliases::led0`
    * `is_ready` checks if device is enabled
    * `configure` initializes GPIO
    * `toggle_pin` toggles output
* Various operations require a mutable reference to the `GpioToken` type


```rust
fn do_blink() {
    let mut led0 = zephyr::devicetree::aliases::led0::get_instance().unwrap();
    let mut led1 = zephyr::devicetree::aliases::led1::get_instance().unwrap();
    let mut gpio_token = unsafe { zephyr::device::gpio::GpioToken::get_instance().unwrap() };
```

## src/lib.rs (3/3)

* Turn LEDs on/off every 500ms

```rust
    if !led0.is_ready() { warn!("LED0 is not ready"); loop {} }
    if !led1.is_ready() { warn!("LED1 is not ready"); loop {} }
    unsafe {
        led0.configure(&mut gpio_token, GPIO_OUTPUT_ACTIVE);
        led1.configure(&mut gpio_token, GPIO_OUTPUT_ACTIVE);
    }
    let duration = Duration::millis_at_least(500);
    loop {
        unsafe {
            led0.toggle_pin(&mut gpio_token);
            led1.toggle_pin(&mut gpio_token);
        }
        sleep(duration);    // Wait 500ms
    }
}
```


## prj.conf

* `CONFIG_RUST` - Rust language support
* `CONFIG_RUST_ALLOC` - Enable Rust global memory allocator
  * Required for heap-using features like `alloc::vec::Vec`
* `CONFIG_MAIN_STACK_SIZE=4096` Change main task stack size to 4KiB
  * Needs a larger stack

```kconfig
## Rust config
# Increase stack size for Rust main function
CONFIG_MAIN_STACK_SIZE=4096
# Enable Rust support
CONFIG_RUST=y
# Enable Rust allocator
CONFIG_RUST_ALLOC=y
```

## CMakeLists.txt

* Call `rust_cargo_application()`

```cmake
cmake_minimum_required(VERSION 3.20.0)

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(hello_rust)

rust_cargo_application()
```

## Build

* Build the project

```bash
cd zephyr-rust-examples/hello_rust
west build -p -b xiao_ble/nrf52840/sense -- -DCONF_FILE=prj.conf -DDTC_OVERLAY_FILE=xiao_nrf52840.overlay
cd build   # zephyr-rust-examples/hello_rust/build
west build # From the second time onwards, just call `west build` inside the `build` directory
```

## Execution

```shell
$ cd build
$ probe-rs run --chip nrf52840_xxAA hello_rust/zephyr/zephyr.elf
      Erasing ✔ 100% [####################]  68.00 KiB @  45.14 KiB/s (took 2s)
  Programming ✔ 100% [####################]  68.00 KiB @  84.49 KiB/s (took 1s)
     Finished in 2.31s
 WARN probe_rs::rtt: Buffer for up channel 1 not initialized
 WARN probe_rs::rtt: Buffer for up channel 2 not initialized
 WARN probe_rs::rtt: Buffer for down channel 1 not initialized
 WARN probe_rs::rtt: Buffer for down channel 2 not initialized
04:54:39.551: [printk] Hello world from Rust on xiao_ble
04:54:43.478: *** Booting nRF Connect SDK v3.1.0-preview1-6ac17a9a45d9 ***
04:54:43.478: *** Using Zephyr OS v4.1.99-b1c76998edb2 ***
04:54:43.478: [00:00:00.311,767] <inf> rust: rustapp: Hello world from Rust on xiao_ble
04:54:43.478: [00:00:00.311,889] <wrn> rust: rustapp: Starting blinky
04:54:43.478: [00:00:00.312,011] <wrn> rust: rustapp: Inside of blinky
```

## Other Achievements

* CFFI is available, so with effort all Zephyr features can be used
  * With effort...
* Things I've confirmed working:
  * Access to I2C-connected 6-axis IMU
  * Calling Bluetooth functions
* Would be nice if embedded-hal was implemented...
  * Should be powerful when integrated with Device Tree...

## Summary and Thoughts

* Tried Zephyr Rust support on nRF52
* Some adjustments needed to get it running
* LED blinking, I2C, Bluetooth can be managed with effort
* The official repository hasn't been updated since around July, hoping for progress
* Samples: https://github.com/ciniml/zephyr_rust_examples