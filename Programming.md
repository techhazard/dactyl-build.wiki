# Programming
Here are general ideas I have about programming the keyboard

## Ideas

### Language: rust
For as much safety as possible
also, I like the language

### Functional
Though purely functional will be impossible, I would like to have most functions be as pure as possible

### Debugging
Send debug output to pc as keyboard presses  
or use serial / remote debugging

### Regarding built-in processor features
Hardware destribed in the reference manual

#### Wathdog (3.3.11)
In minimal-embedded-rust the `panic!` is implemented as literally `loop {}`.
[I found out that the chip has a watchdog](https://github.com/awesomefireduck/dactyl-build/wiki/Diary#2017-12-27-research-the-curious-incident-of-the-whatchdog-in-the-night-time) and I thought that I might use it to reset the device on a panic

#### Interrupt controller (3.2.2)
Possibly use each keypress as interrupt. Works best if everything is functional.

#### System mode controller (3.3.2)
set power mode or suspend device entirely
use as much as possible to save power


## Resources
#### to build upon
- [cbiffle/minimal-embedded-rust](https://github.com/cbiffle/minimal-embedded-rust)
- [thiagopnts/rustico](https://github.com/thiagopnts/rustico)
- [hackndev/zinc](https://github.com/hackndev/zinc)
- [japaric/cortex-m-template](https://github.com/japaric/cortex-m-template)
- [japaric/xargo](https://github.com/japaric/xargo)

#### for debugging and testing
- [ve3wwg/teensy3_qemu](https://github.com/ve3wwg/teensy3_qemu)
- [snipsco/dinghy](https://github.com/snipsco/dinghy)
- [thiagopnts/rustico](https://github.com/thiagopnts/rustico) though x86, it uses qemu, so might be useful to look into

#### to use
- [japaric/m](https://github.com/japaric/m)
- [rust-embedded/fixedvec-rs](https://github.com/rust-embedded/fixedvec-rs)
- [japaric/alloc-cortex-m](https://github.com/japaric/alloc-cortex-m)
- [alexchandel/keystroke-rs](https://github.com/alexchandel/keystroke-rs)
- [alexchandel/keystroke-rs](https://github.com/alexchandel/keystroke-rs) check the pull-requests
- [dcuddeback/libusb-rs](https://github.com/dcuddeback/libusb-rs) requires libusb, so that's a maybe
- [robigalia](https://robigalia.org/) but it most likely won't compile out-of-the-way for ARM and it's likely to be too big

#### using [the driver that ccMSC wrote for the Corsair keyboards](https://github.com/ccMSC/ckb).
- [Geal/nom](https://github.com/Geal/nom) might not work due to nostd so I might need to fork and remove all std stuff (if any)

#### porting keyboard driver/interface
- [jameysharp/corrode](https://github.com/jameysharp/corrode)

#### teensy 3 manual
- reference manual: https://www.pjrc.com/teensy/K20P64M72SF1RM.pdf
- electrical spec: https://www.pjrc.com/teensy/K20P64M72SF1.pdf
