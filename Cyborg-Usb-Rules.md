This page is about the rules on the cyborg, used so that tou won't have to look for the right usb connection in the /dev folder, but rather just use the designated name.

The designated names are:
- Led Dome: led_dome
- Mode Selector Box: mode_selector_box
- Zed Camera: zed_camera

Take a look at the file _CyborgUsbRules_ in the _CyborgRobotInfo_ folder in the workspace for what the rules are. 
Have a look at this website for more information about writing udev rules: http://www.reactivated.net/writing_udev_rules.html#sysfstree

Remember to change the rules if any of the components are changed.

## Setting up the rules on a new or reset computer ## 
1. 
skrive resten...

## Possible Errors ##
If you encounter a "permission denied" error when using the rules, it might be because one or several have been bound to an event instead of the usbport. To check go to /dev/ write " ls -l <rulename> and if it's shown as an event. 
- Try using "sudp rm <rulename> to remove the rule and then update the rules using "sudo udevadm control --reload, and then "sudo udevadm trigger" in that order. This should reload the rules. 


hadde noe mer men glemte det...
si hva regelfilen skal hete!


## Rule Examples ##
```
ATTRS{idProduct}=="62f0", KERNELS=="1-3.4", SYMLINK+="camera_drive"
```

