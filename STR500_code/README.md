# Granular sampler for Daisy (STR-500)
This is a granular sampling system that runs on a Daisy Seed microcontroller. As the name implies, this is the new version of the code, which I mainly did in an attempt to make it more efficient. That failed, but it resulted in patches that are much cleaner, easier to read, and easier to maintain. So that's something.  

Written in Pure Data. The easiest way to get it running on a Seed is to use PlugData for compiling. I use the "Big + SDRAM" SRAM setting in the compiler to allow for the relatively long sampling time. I set the blocksize to 128 for now. *note: I previously set this to 100, but I think this would very occasionally cause the code to get stuck while running on the Seed. I'm not totally sure but I think this is fixed by setting the blocksize to 128 or 256 instead.*

For a step-by-step demonstration of flashing a new Daisy Seed with this code, watch this video: https://youtu.be/BN6O2XX6sH4

The process is slightly simpler for flashing the code to a Seed that has already had this code (or other code that also requires the bootloader). Another video will follow at some point showing how that works.

This granular patch is essentially the same as the ys.granular system also available here on my github: https://github.com/yannseznec/ys.granular

The main difference is that this version does not use the [clone] object, which is not supported by the Heavy compiler required by the Daisy Seed. There are probably a few other similar changes that I can't remember right now.

This patch is particularly designed for use with a Gametrak string controller, resulting in a gestural sampling machine that I call the STR-500. If you've made it this far I suspect you are aware of that thing by now.

For the STR-500 on Daisy Seed there is a JSON file (STR500_definitions.json) included for getting the interface elements (buttons, switches, Gametrak) connected to the Seed correctly. 

## Known issues
- As noted above, very occasionally the instrument seems to get "stuck" playing a sample. The buttons and switches stop responding but the string controls continue to work. My current theory is that this is caused by using a blocksize of 100 in the compiler, and it is fixed by using a blocksize of 128 or 256. I'm still not certain of this, so please let me know if you still have that issue, or if you have managed to figure out a way to fix (or even just consistently reproduce) this issue. If it happens, turning the instrument off and on again fixes it. 

- When the instrument has been left switched on for a very long time (over 11 hours, I think), the audio gets extremely distorted. I have not worked out a fix for this yet! The short term solution is to just...not leave it on for that long. Turning the device on and off again fixes this.

- The string calibration can get a little funny in certain situations. In particular, when you set a "minimum" value, this will often place your "maximum" value at something higher than it was before. I have tried fixing this but have not yet had success. I will keep trying! In the mean time, it's best to reset your desired maximum each time you set the minimum. 


