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
In [minimal-embedded-rust](https://github.com/cbiffle/minimal-embedded-rust) the `panic!` is implemented as literally `loop {}` ([no, really!](https://github.com/cbiffle/minimal-embedded-rust/blob/master/src/main.rs)) 
[I found out that the chip has a watchdog](#link-to-daiary-2017-12-27) and I thought that I might use it to reset the device on a panic

#### Interrupt controller (3.2.2)
Possibly use each keypress as interrupt. Works best if everything is functional.

#### System mode controller (3.3.2)
set power mode or suspend device entirely
use as much as possible to save power


## Resources
#### to build upon
- https://github.com/cbiffle/minimal-embedded-rust
- https://github.com/thiagopnts/rustico
- https://github.com/hackndev/zinc
- https://github.com/japaric/cortex-m-template
- https://github.com/japaric/xargo

#### for debugging and testing
- https://github.com/ve3wwg/teensy3_qemu
- https://github.com/snipsco/dinghy
- https://github.com/thiagopnts/rustico (uses qemu, might be useful to look into)

#### to use
- https://github.com/japaric/m
- https://github.com/rust-embedded/fixedvec-rs
- https://github.com/japaric/alloc-cortex-m

#### using [the driver that ccMSC wrote for the Corsair keyboards](https://github.com/ccMSC/ckb).
- https://github.com/Geal/nom (might not work due to nostd)

#### porting keyboard driver/interface
- https://github.com/jameysharp/corrode

#### teensy 3 manual
- reference manual: https://www.pjrc.com/teensy/K20P64M72SF1RM.pdf
- electrical spec: https://www.pjrc.com/teensy/K20P64M72SF1.pdf
