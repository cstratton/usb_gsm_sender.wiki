## Texane's stlink project## -- Flash and Debug

This open source project [github repository](https://github.com/texane/stlink) has long been a favored solution for working with the inexpensive and flexible Discovery series of boards from ST. It has now been updated to work with the MBED-ified debug chip on the Nucleo boards, too, where it provides an alternate flashing mechanism and so far the only gdb solution which I have personally gotten to work on them.  

To use these, I add the following two Makefile targets


    flash:  $(PROJECT).bin
    	(killall -s 9 -q st-util ; echo) #get rid of any previous instance
    	st-flash write $(PROJECT).bin 0x8000000
    
    debug:  $(PROJECT).elf
    	(killall -s 9 -q st-util ; echo)
    #       run the interface widgit in its own little window in the upper right - optional
    	mate-terminal --geometry 48x10-0+0 --hide-menubar -t st-util -e st-util & 
    #       if that doesn't work, you can first run st-util manually in a different terminal
    	arm-none-eabi-gdb -ex "target extended-remote :4242" $(PROJECT).elf
    	(killall -s 9 -q st-util ; echo)	
    

## MBED Virtual Disk ##

This seems to work much better than earlier attempts at such a thing (anyone remember the horror which was st-link/v1 with broken mass storage emulation thrashing in agony?)

Basically, you just copy the .bin or .hex file to the target disk and wait for the blinkenlight to stop, well, blinking.

Ah, but which should you copy, the .hex or the .bin ?   It doesn't seem to be consistent - build an online mbed project, see which type of download it gives you, and use the same type of output from your offline builds.

MAC users take note:  There's some indication that this won't work with at least some versions of OSX.  You may need to change permissions on the "defective" disk to make it writable, and you can try using dd with conv=notrunc instead of a traditional copy command.   Not having an OSX device here at the moment, I've not had a chance to test this.
