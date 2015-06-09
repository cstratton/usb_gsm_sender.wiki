Embedded development goes nowhere without a compiler or linker.
And serious organizations don't rely on tools they can't use in an automated build system.
IDE's can be fun, but IDE's are optional!

## GCC ##
I personally like to use a vanilla gcc cross compiler for most of my embedded work.  No, it's not the best compiler for every purpose, but it is generally a usable one, and it has the great advantage of being consistent even when you change chip vendor, or target family.

At present I am working primarily 

"arm-none-eabi-gcc (GNU Tools for ARM Embedded Processors) 4.8.3 20131129"

Which, after giving up on Code Sourcery builds, I believe I may have obtained from Launchpad at

https://launchpad.net/gcc-arm-embedded/4.8/4.8-2013-q4-major

For all my preference of their simplicity and flexiblity though, GCC driven by Make still has the problem of often requiring a lot of juggling to get from a chipvendor's example for some pay-through-the-nose headache of a Windows-only toolchain, to a working build setup for open tools.

Enter a solution from an unexpected corner:

## MBED ##

Yes, [that mbed](http://mbed.org/) - the cheese-whiz solution for embedded development without leaving your web browser, or so I had long thought.  After recently failing to get anywhere trying out a Hackathon-freebie Kinetis KL25Z Freedom board to do anything under Linux, I logged into mbed and played with some examples.  After a detour of booting a spare laptop into windows long enough to update the interface chip's firmware (suspected Linux solution later), I was mildly surprised at how easy it was to get a working build - and found I could even save the resulting binary directly from my browser to the fake disk which the interface chip provides.

But that's not what changed my mind.  #Rather, it was the discovery that I could right-click on my project, and **export a zip file containing GCC compatible sources and a working Makefile to build them.**

Granted, this capability isn't perfect - but it is still a lot better than trying to wrestle the typical chip-vendor's demo into working form.  Some specific known issues:

* The dates in the downloaded archive may be wrong, (possibly in the future ?) and thus confuse make.  To account for that, the first thing to do is a unix incantation of a form such as "find | xargs touch" to set the date on everything to the present _before_ even trying to build.

* While you can generally under Linux write project binaries to the normal emulated disk to flash the target, this doesn't seem to work for writing an updated firmware to the interface chip itself, in hold-the-button-down-while-plugging-in mode.  I've seen it suggested but not managed to fully confirm that this can be accomplished without booting up a windows box, by using dd instead of a copy command, something along the lines of

   _dd if=newfirmware.bin of=/media/username/BOOTLOADER/whatever.bin conv=notrunc_

* It is rumored that some version of OSX can't write even normal firmwares to the target due to issues between the fake drive and the operating system.  Perhaps the dd optional will work there, too - don't have one here at the moment to test.

* Not all targets support exporting to GCC & Make - for example, the BLE Nano doesn't.  Often another board for the same chip can be used as a stand-in, for example the a larger nRF51822 board.  But then the resulting Makefile may turn out to be a bit broken, referencing different dependencies that inlucded in the download, or failing to take some steps... that's a complaint mostly tangential to this project, as so far I've only seen it with the nRF51822, which doesn't have USB host capability anyway.

* Make sure that any project on which you plan to do serious post-export hackery, has been changed to use the mbed-src version of the libraries in which you will be able to make changes, rather than the pre-compiled mbed API library which is the usual dependence for most anything there.  As far as I can tell, you can just import mbed-src and delete mbed.

* If building the same codebase for multiple targets, it would be really nice to clean up the Makefile, abstract out the target uniqueness, and have one source tree that builds to multiple project directories, flashes multiple distinct boards, and fires up appropriate gdbservers on request.   I'm actually _almost_ there, but it is a bit complicated by the fact that the structure and naming patterns of even things as common as cmsis aren't quite the same between different boards with the same family and vendor of part, let alone between an STM32F4 target and a KL25Z one.