After a long time, the project continues. We have new materials and testing it, we encountered our first problems:

Raspberry Pi 3 with ubuntu mate won't work properly with HDMI to DVI converters, so this needs to be done in order to make it display image:

edit config.txt in /boot/:

hdmi_force_hotplug = 1


hdmi_drive=1