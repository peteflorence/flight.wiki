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

We were hung up on two cameras.  This issue might be helpful https://github.com/ros-drivers/pointgrey_camera_driver/issues/8

This was also helpful: https://github.com/KumarRobotics/flea3/blob/master/README.md

To get two cameras to work, we did the following.  First edit the file `/etc/default/grub`, for example by:

```
sudo subl /etc/default/grub
```

And change the line 

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

to

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash usbcore.usbfs_memory_mb=1024"
```

And then run

```
sudo update-grub
```

Then reboot Linux.  To ensure that it has actually changed, try:

```
cat /sys/module/usbcore/parameters/usbfs_memory_mb
```

And check that it has changed to `1024`


No idea why, but sometimes the first frame that is captured has a splitting issue.  Run the camera capture again, and hopefully it works fine.

## Calibration

Use AprilCal for intrinsics

Use OpenCV for extrinsics

### AprilCal

Installation instructions: https://april.eecs.umich.edu/wiki/index.php/Download_and_Installation

### OpenCV

Actually just use OpenCV

For intrinsic cal:

```
./opencv-calibrate -c deltawing-stereo-odroid-cam3.conf 
```


### Next Steps


- Do a better calibration

- Question:

What is the demo that we want to do?



