PyTimeOutDevicesWatchdog

=================
API written in python to interface with the Timeoutdevices 2400 unit. See http://www.timeoutdevices.com/userman.htm for more information.

This can be used for those writing automation scripts in python and who need to interact with the on, off, reset functions of the Timeoutdevices 2400 unit.

Usage
------------------

Turn off and on your subject device:

```
power_switch_port = "/dev/ttyUSB3"
power_switch = watchdog.TimeoutDevice2400(power_switch_port)
power_switch.off() # Subject device is turned off
sleep(5) # Power off cycle may take 5 seconds to settle physically
power_switch.on() # Subject device is turned on
power_switch.close()
```



