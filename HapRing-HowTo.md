# Installation

* Plug in the Bluetooth USB Dongle
* Switch on the haptic ring (Little black switch on the right side; switch near USB -> on)
* Pair the Haptic Ring (Windows Settings -> Devices -> Bluetooth). Device name: HCI_FingerCap. Ensure that the state is *Connected*, not only *Paired*
* Start the Bluetooth Server (if it is not installed on the computer, ask Oscar)
* Check the console window
  * There has to be a lot of logging (IMU Q ...) this is showing the magnetometa data
  * press both buttons and ensure the press is logged
  * press the fingertip and ensure its logged
  * press the joystick and ensure its logged

# Troubleshooting
*No IMU Logging:* Focus the Bluetooth Server Console and Press `O`.

*IMU logging is always 0:* Restart the device

*No logging at all:* Ensure the ring is **connected**, not _paired_ (dis- and reconnect)
