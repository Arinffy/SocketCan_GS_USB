# SocketCan_GS_USB
## INFO 
When a general CAN device is mounted, it typically includes both ACM (Abstract Control Model) and GS (Gadget Serial) drivers. The ACM driver is pre-installed in most devices, but the GS driver is not pre-installed in some embedded devices.
 - The ACM driver is commonly used for serial communication interfaces (like USB-to-serial adapters)
 - while the GS driver specifically refers to the gs_usb module for SocketCAN-compatible USB CAN adapters. 
 - In embedded systems (e.g., certain ARM-based boards or IoT devices), the GS driver may need to be manually compiled and loaded as a kernel module, as it's not always included in the default kernel image, unlike the more ubiquitous ACM driver. 

## Use
```bash
# mkdir build folder

# build
make
# load
modprobe can_dev can
insmod gs_usb.ko
```

## Cite
https://github.com/HubertD/socketcan_gs_usb