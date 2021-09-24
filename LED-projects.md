Here are a bunch of LED projects that I've done, with notes on the new things
I've done with each one. (They're in subject/chronological order ... ish)

## pre-covid-19


 * 1st project christmas tree -- upcycling. esp8266. lua. lua one-shot continuations. this was my first electronics for a long time and awful in many ways (eg soldering quality. construction of holes in case by jamming a soldering iron through because no dremel)

 * LED goggles -- attiny85. C (which I knew from years ago but hadn't touched) on microcontrollers. PRNGs. SO MUCH C FUN! Maybe i will gift to alice?

 * lua rainbow thermometer - more complicated lua. talking to home wifi and data-logging off the device. onewire bus. temperature probe(s) - it broke for a while because I removed the external probe I used to have on it (that I used for sous-vide and have subsequently lost...).  winter 2020 I could fix this up again with more experience. probably some shared code with the lua christmas tree for driving events.

### Halloween

For LSC Halloween a few years I made projects:
 * 2nd project halloween wizard staff for LSC halloween party -- now dismantled. attiny85. capacitive touch sensors for proximity. probs photos around?

 * game tshirt -- sewable electronics. BBC microbit. micropython. for LSC halloween two years in a row. frustrated by micropython code size limits (due to RAM not ROM requirement). out of time both times. still kinda in progress?


## covid-19 lockdown era

### wall decorations:

 * red constant-current mask. transistors to drive constant current rather than resistors across LED. making mask using modroc strips (collaborative project with katie). first thing i've made as a permanent wall decoration rather than as a geek thing.

 * swirlclock. neopixel fairy light string. driving neopixel from rasperry pi. -  first thing i've made a second one of to give to someone else. Ongoing adventures with seeing what breaks in someone else's house and having to fix via zoom (and one in-person visit). Rebuild this again in Berlin and expanded it so it can have modes implemented in other languages, as a platform for language experimentation.

 * jamjar-repurposed: take away the jam jar, you just have a string of lights with the same cool patterns. gave away two of these. made 2x snappable-proto-boards. Then ordered some PCBs - had to find a vendor (aisler) and learn how to use KiCad. looks good just draped around stuff/people, or attached to wall. 3xPCBs not arrived yet (minimum order was 3). Minor pcb fault but nothing serious. post-brexit supply problems with the USB connector I use, though! Made a bunch of these and given them away.

### lamps:

 * beer bottle. putting 24 white LEDs in a bottle. "upcycling". ornament making. verowire. snappable breadboard. big red toggle button. this was a move away from trying to put fancy electronics in every project and do something that was electronically simple.

 * marmite(1).  switch mounting. dremel use. gift for mother. first thing i've built as a gift for a person. similar to the beer bottle, electronics wise, so in some sense a v2 of that. [someone requested their own one of these too]

 * coronabottle: cross-compiling rust on attiny85. rotary encoder to actually control something - twiddleboard used a colour one earlier but nothing serious. (using 8-led cube PWM tecniques, but rewritten in rust, aha) i've previously use rust in bike wheel project, but compiling and running on ARM. trying colour spectrum using non-RGB: red, yellow and white LEDs to allow a shift through a fire-like spectrum. given as gift. bluetack bottletop.

 * marmite2: a slightly better build: power through the side of the lid, not the top, with the component being a PCB mountable USB connector which I've put onto snappable board. and the LEDs are now split over 4 separate boards, stuck (with glue gun) onto the inside of the lid. rather than a mini-board hanging down off switch, which marmite1 was. The main problem with this build was that with the usb connector on the side of the lid, it cannot screw onto the jar entirely. given as gift.

 * jamjar: the neopixel string from my spiralclock, stuffed in a jam jar. Pi Pico running circuitpython. Rotary encoder to change modes. Has a similar feel software-wise so far to spiralclock. snappable protoboard ot make a board that fits nicely on top of the Pi Pico. github repo: CONFITURE


### out and about:

 *  bike wheel. dotstar. circuitry mounted in bike. magnet sensor. very realtime (wheel spinning speed). persistence of vision. rust in realtime - i did lots of digging starting with some python code, to understand how to get the SPI rate up - moved from python to rust.   later: modes like swirlclock. rendered text (really, just a rendered bitmap).  later: original battery was a poundland usb stick. upgraded to a 8800mAh lipoly with an inline charger which allows external power to be connected/disconnected without disconnecting the Pi, which means I can run external power when coding, disconnect to spin the wheel, and reconnect, for better dev cycle. Takes a *long* time to charge. I've only seen it fully charged once in the last month. There's a high current charge board available (1000mA, this one is 500mA).  level shifters causing problems - removed those. snow damaged at tempelhof.  originally tried a PLL, but realised a simpler "assume this rotation is as long as the last one" worked much better. Trying out a ziplok for water resistance.

 *  not completed: dog collar. animal mounted. fiddling with power supplies. HSV colour model for rainbows. need to redesign with smaller CPU board and battery as the target dog is smaller than I imagined.

### trinkets:

 *  attiny85 8-led cube. multiplexed PWM in software driving 8 LEDs from 5 pins. small (9x9) circuit board. ATtiny without the arduino firmware/bootloader. gamma correction in C.

 * FPGA rotary encoder twiddleboard: TinyFPGA-BX FPGA, verilog (in github repo), rotary encoder, PWM-in-FPGA, rotary-encoder-in-FPGA, counter-in-FPGA. This was on breadboard, and now dismantled.
