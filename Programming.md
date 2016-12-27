# Programming
Here are general ideas I have about programming the keyboard


### Language: rust
For as much safety as possible

### Functional
though purely functional will be impossible, I would like to have most functions be as pure as possible;

### Debugging
send debug output to pc as keyboard presses  
or use serial / remote debugging

### Resources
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
