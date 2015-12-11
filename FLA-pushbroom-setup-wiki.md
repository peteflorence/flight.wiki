#FLA pushbroom wiki


Install flycap (Point Grey's piece of software) to visualize camera: https://www.ptgrey.com/tan/10548.  Flycap will install globally.

To run flycap:

```
flycap
```

Make sure the camera comes up as USB 3.0.  If it comes up as USB 2.0, unplug and plug back in.

To adjust parameters in flycap, go to the settings tab (the gear up in the icon menu) and adjust.  Adjusting these will only be temporary, but allows you to tune them and see results.

Can save permanent camera settings by going into the advanced camera settings tab (on the left, in the settings window).

To figure out how to use the flycapture SDK, we looked at several of the examples that shipped with flycap.  To run one:

```
cd /usr/src/flycapture/src/
cp _examplename_ -r ~/
cd
cd _examplename_
```

Then edit the Makefile to not say anything about OUTDIR.  Then

```
make
./_exammplename_
```

The SaveImageToAviEx worked well.

We are hung up on two cameras.  This issue might be helpful https://github.com/ros-drivers/pointgrey_camera_driver/issues/8


https://github.com/KumarRobotics/flea3/blob/master/README.md




