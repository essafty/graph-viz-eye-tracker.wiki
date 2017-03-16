* We use the iSpace and the Computer `Trinidad`
* You need to have the hapring, keyboard and mouse on the desk for the participant
* Connect a 2nd keyboard for your own use
* Connect a 2nd monitor for the eye tracking controls

## Eyetracker preparation
1) World Window:
    - `detection and mapping mode` = 2D

    - Both eyes windows should be activated

    - `Surface Tracker` plugin is activated with a detected surface by name of "Surface 0"
    - Make sure only 1 surface exists (named Surface 0)
    - Under `Surface Tracker` tab, `2D localization` is turned on.

    - Under `Calibration` controls. `calibration Marker size` is set to 1.40

    - Make sure `Pupil Remote` plugin is activated

    - Under `Capture Source` tab: Make sure `resolution` is set to 1280x720 and `Frame rate` to 60. <-- important
2) Eye:
    - Make sure `Mode` is set to `Algorithm`

    - Make sure `Resolution` is 640x480 and `Frame rate` is 90.

## HapRing preparation

* Plug in the Bluetooth USB Dongle
* Switch on the haptic ring (Little black switch on the right side; switch near USB -> on)
* Pair the Haptic Ring (Windows Settings -> Devices -> Bluetooth). Device name: HCI_FingerCap. Ensure that the state is *Connected*, not only *Paired*
* Start the Bluetooth Server (if it is not installed on the computer, ask Oscar)
* Check the console window
  * There has to be a lot of logging (IMU Q ...) this is showing the magnetometa data
  * press both buttons and ensure the press is logged
  * press the fingertip and ensure its logged
  * press the joystick and ensure its logged

## Participant preparation
  1. Say hello to the participant
  2. Let him fill out the sheet about his person
  3. Ask if he needs VP-hours and hand over the sheet for that

## Eyetracker preparation per participant

  4. Put the eyetracker on the head of the participant
  5. Start the pupil labs software
  6. Open the eye cameras (on the right side select eye1/eye2)
  7. Try to adjust the eye cameras (put them as much on the bottom and on the side as possible)
  8. Let the participant look in the extremes and check if the eye cameras can still track the pupils
    - Under `pupil detection 2D` tab: 
      - Increase/Decrease the pupil Min and Max such that the green circle doesn't leave the boundaries in the visualization 
      - Increase/Decrease the pupil intensity range such that the blue area on screen only covers the pupil (and perhaps the reflections)  
  9. Ask the participant to put his head on the chin rest
 10. Ask the participant if the cameras occlude parts of the screen (re-position head and eye cameras) 
 11. Start our Unity App
 12. Start the surface tracker plugin and add the surface (remove it first)
 13. Start the Python Calibration Script (open cmd in the same folder where the script is and start `python calib3d`). The script now waits until it gets input from Unity

## The Experiment

 14. Make sure the participant has Mouse and Keyboard
 15. Put the Hapring near the participant
 16. Let the participant click on the button in the unity app
 17. If Unity tells him to wait for the calibration, start the calibration of the eyetracker by switching the focus to the pupil labs software and press c
 18. Restart if the result is not good enough (the red dot has to be roughly where the participant looks). 
 19. Switch the focus back to Unity and press the "end" key
 20. If the app demands the custom calibration, let the participant do it. Ask the participant if he needs a short break after one layer is done. Press "5" after some time.
 21. Help the participant in the training phase if he has a problem with the task. But * !dont explain the best way! * (in your opionion) to do the selection, this would bias the results too much. 
 22. If the app demans the calibration in a later phase, go back to 17
 23. After the App terminated say thanks and give him a cookie

# Possible problems:

## Hapring
*No IMU Logging:* Focus the Bluetooth Server Console and Press `O`.

*IMU logging is always 0:* Restart the device

*No logging at all:* Ensure the ring is **connected**, not _paired_ (dis- and reconnect)

## Eyetracker
* If the user can't select anything with the eye tracker, make sure (on the control monitor) that the surface is detected (markers are blue & there is a red rectangle)