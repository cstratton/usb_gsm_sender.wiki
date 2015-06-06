CMSIS-DAP HID adapters need two udev rules, not just one!!!!!!

https://github.com/signal11/hidapi/blob/425ef9f86e8745ddd5ef5172ef6a607d65cd9726/udev/99-hid.rules

# HIDAPI/hidraw
KERNEL=="hidraw*", ATTRS{busnum}=="1", ATTRS{idVendor}=="04d8", ATTRS{idProduct}=="003f", MODE="0666"