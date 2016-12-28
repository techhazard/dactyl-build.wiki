# Diary
Here I will make notes about my journey

### Some days between repo init and 2017-12-27
- initialized repo
- did some research on the microcontroller recommended for the dactyl (teensy 2.0)
- tried to run blink device on my arduino nano (same/similar chip), was quite a hassle (can't remember if I got it working)
- decided I wanted to use an ARM board instead (rust has pretty good ARM support already)
- discovered that the teensy 3.2 is an ARM board and only sligthly larger than the 2 and decided to use that
- ordered several parts that have since arrived
- used the blink

### 2017-12-27: Research! The curious incident of the whatchdog in the night-time
I did a lot of research today, and in doing that I found out that there are a lot of resources availiable already (^^,). The rust community is so amazing!
However, almost none of those are teensy 3 specific, so some work on my part is required :3 .  
In the end I created the Programming section and added a lot of ideas and links to it.  
Oh! I also found out that the teensy 3 / ARM Cortex M4 has an interrupt controller (which is very common in modern architechtures) So I thought that I use that for keypresses (not one per key, I don't have nearly enough).  
Almost next to that I see the term whatchdog, which I know as a software program that restarts another deamon (or the whole OS) if another program suddenly stops working, so that peaks my interest. It turns out that the whatchdog in hardware(!) might be useful. It looks like I am required to write to a specific register, otherwise it resets.
Since in [minimal-embedded-rust](https://github.com/cbiffle/minimal-embedded-rust) the `panic!` is implemented as literally `loop {}` ([no, really!](https://github.com/cbiffle/minimal-embedded-rust/blob/master/src/main.rs)), the whatchdog instantly becomes useful! (because a loop that is equivalent to `while true; do nothing` does not write to the register)

