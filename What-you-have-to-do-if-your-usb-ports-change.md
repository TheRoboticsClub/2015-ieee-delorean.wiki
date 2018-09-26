Hi! If you are here it's because you are tired of your usb ports changing each time you start the car, we've found the solution:

1. Execute `lsusb` to list the devices you have connected
   You will obtain something like: `Bus 006 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub
` where `1d6b` is the vendorID and `0001`is the productID, take notes of this numbers.

2. Go to `cd /etc/udev/rules.d/` and edit the file `10-local.rules` (The name can change in your machine)

3. Add this to the file: `ACTION=="add", ATTRS{idVendor}=="youridVendor", ATTRS{idProduct}=="youridProduct", SYMLINK+="theNameYouWant"`

4. Reload the rules with `udevadm control --reload-rules`

5. Shut down and boot your raspberry, you can check if all is done with `ls /dev/theNameYouWant`

6. Because we changed the port's names, we needed to update the launch file and make a new request to the system:

`sudo systemctl daemon-reload && sudo systemctl stop car`

`rosrun robot_upstart install car_drivers/launch/car_drivers.launch`

`sudo systemctl daemon-reload && sudo systemctl start car`