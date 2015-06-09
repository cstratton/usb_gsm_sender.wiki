## STM32F401RE Nucleo -- **TESTED**

At the moment, this looks like the best choice.  It's cheap ($10.33), generally available, well supported by both [mbed](https://developer.mbed.org/platforms/ST-Nucleo-F401RE/) and GCC, the latter working well with the flashing and debug solutions from current versions of the open-source [stlink repository](https://github.com/texane/stlink) right here on github. 

Handy features include a prominent reset button, a lot of I/O breakout (some of it Arduino form-factor, though 3.3v), and presumably it inherits the ST Discovery board's ability to flash and debug off-board  targets, though perhaps not via the mbed virtual disk mechanism (untested).

One downside of this board is that there is no USB connector for the target chip at all - the upside is that instead of searching for the right adapter cable for host mode, you can just hack the end off an extension, and wire it in to the headers yourself (this is 12mbit/s USB fullspeed and the ugliness is only a few cm from the end of the line.  Lack of a clean signal routing could be more of an issue at 480mbit/s high speed, but the chip can't do that without an external transceiver anyway)

## STM32F411RE Nucleo -- **TESTED**

I picked up the F411 board at the same time as its F401 cousin above, and have not had time to really delve into the differences, though the cardstock insert suggests this one can be clocked at 100 MHz vs. the 84 MHz limit of the F401.  This one should also be supported with mbed online.  On a whim as a quick test I simply flashed the binary fro my F401 build to it and moved over the USB wires to the same pins.  It booted (no doubt with the PLL programmed for only 84 MHz), modeswitched the USB dongle, and got affirmative responses to its commands - which is not really surprising as ST's parts are fairly compatible in their peripheral details and to a large degree pinout between family members. Though there are some big jumps between the F1 parts and the others!

## STM32F405 on Custom Board -- **TESTED**

I had on hand an abandoned toner transfer etched "1.5 layer" board of my own design for the powerhouse STM32F405 chip ($10 for the chip alone) that I only ever installed enough parts on for the crudest of tests.  Once I got this project working on the KL25Z, I borrowed an STM32F407 target configuration on mbed and adapted it into a Makefile and sources targeting my board.  Ultimately this worked, but it took a long time to discover that, as I hadn't realized that the mbed sources encode the primary debug UART pin assignments in two places rather than one, so the _real_ output was still going to UART6, rather than UART1 which is connected on my board.

## STM32F4 Discovery ## -- UNTESTED, probably works

Given that this has a higher pin count version of the chip on my custom STM32F405 board, it is assumed that this will probably work with minor changes to the Makefile project.  The F4 Discovery board is a pretty good deal - a $10 chip already on a board with a debugger and a USB target connector for only around $15.  But it is not a supported mbed target, so probably won't be easy to get working with the online build system.  If you want to try, I'd start with the configuration for the [Seeed Arch Max](https://developer.mbed.org/platforms/Seeed-Arch-Max/), make sure to import mbed-src in place of the compiled mbed component, export a Makefile project, and make sure to change the debug UART to whichever one you plan to connect back to your host.  Confusingly, this is referred to in one place as "STDIO_UART", and elsewhere as "USBTX/USBRX", in reference to the CDC/ACM USB-Serial converter built into mbed-enabled interface chips.

    mbed-src/targets/hal/TARGET_STM/TARGET_STM32F4/TARGET_ARCH_MAX/PeripheralNames.h
    #define STDIO_UART     UART_1 //was UART_6

    mbed-src/targets/hal/TARGET_STM/TARGET_STM32F4/TARGET_ARCH_MAX/PinNames.h    
    //USBTX       = PC_6,	/* USART6 */
    //USBRX       = PC_7,
    USBTX       = PA_9,	/* USART1 */
    USBRX       = PA_10,


## Kinetis KL25Z Freedom Board -- **TESTED**

This was actually the first board I got working, simply by borrowing a [USB project for the KL46Z](https://developer.mbed.org/users/va009039/code/KL46Z-USBHostMouse_HelloWorld/) and setting my target to the KL25Z - the author of the codebase was nice enough to check for that possibility in the target conditionals, too.  To power the modem I just soldered a wire between the ferrite on the interface USB socket and the one on the target socket - meaning the experiment can draw power from a host PC during debug, or a USB charger or power brick for stand-alone use.  A USB mouse example for this configuration worked right off the bat, and from there I was able to figure out how to do the necessary USB bulk operations to modeswitch the dongle and then command it to send USSD messages.

## Teensy3.1 - MK20DX256  -- Not so much :-(

Unfortunately I have not been able to get this to work.  The availability of one of these $20 modules at a hackathon made it the initial target for this project.  But dealing with the USB host challenges seemed beyond the scale of a weekend, so I did the first version with a more expensive UART-connected GSM modem (Adafruit FONA) instead.

Ultimately I have tried to make the Teensy host the dongle in two different ways - using a [very very alpha Teensy-duino USB host library](https://github.com/felis/UHS30) which it's author claims to work but for me produces no response from the modem or any other mass storage device.  Nor later efforts attempting to adapt an K20D50M MBED project for this closely related chip.  The latter *almost* works - after patching the library to wait until an SOF status bit reaches a satisfactory condition, I can talk to the modem enough to kick it out of mass storage mode and into operational mode.   And I receive superfluous status updates on the bulk in pipe.  But none of my write attempts subsequent to the mode change command seem to have any effect.

For a while I wondered if this could be a power problem, as the Teensy design as a ~500ma PTC fuse on the power input, which with the way I've wired things up for hosting becomes the power output to the GSM dongle.  GSM radios are notorious for high pulsed power draw.  But I just used my brand new budget little hot air station to replace the PTC with a 0-ohm 0603 jumper, without any change in observed behavior.  Given that this isn't any worse than the roundabout ways I'm providing power on the other boards, I don't think it's a power problem.  If I was going to dig into it further, I'd either try to borrow a USB analyzer, or more likely set up one of my other eval boards as a USB peripheral and have it report on its debug UART what the Teensy host is (or isn't) doing to it, especially in comparison to what the working implementations do.

An additional downside of the Teensy3.1 platform for a USB host project is that being based on a bootloader (injected into RAM at runtime by another tiny MCU), it is designed to be end-user programmed only through the very same USB port where the modem would be connected.  It's easy enough to get debug output with an off-board USB serial, but every time you change the program you have to swap USB cables, plugging in your development machine in place of the modem.  It's really too bad the bootloader doesn't support a UART loading mode, too, but of course, trying to use the board this way is off-label to begin with: the board layout includes some vague thoughts of host mode (chiefly a space on the bottom for a huge VBus capacitor), but there has been no _official_ movement towards supporting it as a feature yet.

## MCHCK / MK20DX32 / MK20DX64 - Unknown

It would be nice if this little low-cost design worked, but given the difficulties with the apparently similar MK20DX256 on the Teensy3.1, I have my concerns.  I picked up a few of the MK20DX64's thinking I might make myself some super-MCHCK derivatives, as the Teensy is overspecked for most of what I contemplate anyway.  But this probably will wait given the difficulties with that Kinetis family I've had so far.

Update - nope, doesn't work.  Gets halfway just like the Teensy3.1's chip from this family.

The K20 proves a bit "interesting" to work with.  RAM is split evenly above and below 0x20000000.  And it likes to go into a reset loop - the magic incantation in the openocd telnet interface to solve that is "kinetis mdm mass_erase".  Also may have to explicitly disable the watchdog before copying data to ram. Crystal doesn't need loading caps, if you program the internal one.

Finally - when hand etching boards, inspect carefully for broken traces!  I turned out to have two, which I only discovered after the fact in going back and looking at a close-up picture I took before placing components.

## MKL25Z64 - WORKS!!

I picked up three of these in little QFN32 packaged Cortex M0's for just over $3 each, as I'm amazed by the idea of having a USB host processor so small and cheap, and figured they'd always make nice USB-serial SWD combination gadgets if nothing else.  Given these are the little siblings of the MKL25Z128 on the tested KL25Z Freedom board, I was fairly hopeful that they wwould work.  Realistically, most people would do better starting with the $12 freedom board... but sub-square-inch boards have a special place in my heart...

And one and a half loooong days later, [it works!](https://lh3.googleusercontent.com/tdpLkosmKaIMqvNV9nLBGzlMd7Yncb_dqVmgatqC_Wc=w879-h659-no).  The chief difficult was with trying to solder a QFN package on a handmade board.  The first pair of boards had some traces melt off while trying to touch up contact around the QFN.  The third board "almost" worked - except that it's on-board 5v regulator quit for some reason, and right as I was overcoming the clock startup issues, it started to get very flaky and refuse to talk to the program.  I found out later, after moving it's clock crystal to yet another board, that it was actually 16 MHz, not the intended 8!   Perhaps the chip was unhappy because it was overclocked!

Board #4 finally worked.  I think two things were key to accomplishing this without have solder paste on hand:   First, although I had a big ground pad under the QFN, I didn't put any solder on it, as I think "floating" on the solder there had been a problem with the earlier attempts.   I tinned the traces on the board, and used braid whenever this resulted in accidentally getting some on the central pad.  Then, I tinned the chip!  This was a process that had already been installed and removed a few times, but I fluxed it up and used a small iron tip to try to tin each of the tiny metalizations.  Without the float of the center pad solder melt, this seemed to work better - I brought things up to temperature with the hot air, pushed it around until it settled in place with my tweezers, and then actually squashed it down while it cooled - anything to get it to make contact with those tiny handmade traces.  Lastly, I went around the edges with a fine iron, wiping towards the IC and up to try to make fillets.  Some QFN's have metalization up the side - these don't, and it made it a lot harder!

In theory this little $3.30 chip should work or either bridge applications or simple data sending - just sending a message at all is using 45 of 64k, though some optimization may be possible.  The board should be able to handle one-wire, i2c, spi, and even analog peripherals.