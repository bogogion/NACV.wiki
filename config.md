# Configuration Guide

This is guide to creating and modifying the configuration file for the camera.

## Reasons for a config file
Although most settings can be easily changed/hardcoded in the code, it is easier to change a simple config file. It also allows for you to share the config file between computers/individuals.

## Location of config file
The location of the config file is determined in main.c

The default location for this config file is 
```
~/.config/NACV/cam.camcfg
```

## Quick parts of the config file
At the start of each section or "class" there will be something like `[CLASS_NAME]`

Example:

```
# AprilTag Detector Settings
[Detector]
N_THREADS: 4; 
```

Your class in this instance would be "Detector"

Currently supported classes are:
* Detector - AprilTag settings
* User - User settings for camera
* Camera - Camera settings for camera (seperate than User)

After the class you'll have your variable name, in this case that is `N_THREADS`. Shortly after you'll have the value.

> **Important note, the syntax is simple and case sensitive, if you are confused on what the syntax may be look at the example above or the example config in the repo**

## Setting AprilTag settings
As with the example above we use [Detector] for our class.
The currently supported values are:
* `N_THREADS` - Type of int, the number of threads the detector will use
* `QUAD_DECIMATE` - Type of float, how much decimation should be applied
* `QUAD_SIGMA` - Type of float, applies blur to the image
* `REFINE_EDGES` - Type of int/bool, turns on or off refining of edges
* `DECODE_SHARP` - Type of float, sharpening to be applied to decimated images

## Setting User and Camera settings
User and Camera settings will look very similar. The quick difference is that User settings are settings that are applied to the image once it is taken, for instance the brightness of the image or contrast. Camera settings affect hardware settings for the camera, such as exposure time or automatic settings.

> These settings will differ from camera to camera, on the pi there is many, however on other USB webcams there might be far less options.

### Finding your setting ids
In order to change the camera settings you must find the ids for each setting.

To find these settings run: (change video0 to another device if applicable)
```
v4l2-ctl --all --device /dev/video0
```

This command should return something similar to
```
User Controls

                     brightness 0x00980900 (int)    : min=30 max=255 step=1 default=133 value=133
                       contrast 0x00980901 (int)    : min=0 max=10 step=1 default=5 value=0
                     saturation 0x00980902 (int)    : min=0 max=200 step=1 default=83 value=0
        white_balance_automatic 0x0098090c (bool)   : default=1 value=1
           power_line_frequency 0x00980918 (menu)   : min=0 max=2 default=2 value=2 (60 Hz)
				0: Disabled
				1: 50 Hz
				2: 60 Hz
      white_balance_temperature 0x0098091a (int)    : min=2800 max=10000 step=1 default=4500 value=4500 flags=inactive
                      sharpness 0x0098091b (int)    : min=0 max=50 step=1 default=25 value=25
         backlight_compensation 0x0098091c (int)    : min=0 max=10 step=1 default=0 value=0

Camera Controls

                  auto_exposure 0x009a0901 (menu)   : min=0 max=3 default=1 value=3 (Aperture Priority Mode)
				1: Manual Mode
				3: Aperture Priority Mode
         exposure_time_absolute 0x009a0902 (int)    : min=5 max=20000 step=1 default=156 value=156 flags=inactive
                   pan_absolute 0x009a0908 (int)    : min=-201600 max=201600 step=3600 default=0 value=0
                  tilt_absolute 0x009a0909 (int)    : min=-201600 max=201600 step=3600 default=0 value=0
                  zoom_absolute 0x009a090d (int)    : min=0 max=10 step=1 default=0 value=0
```

Now you are able to see the difference between User controls and Camera controls. These are different in the config due to having different class ids.

Once you have the id for your setting, for this example we'll use brightness

```
[User] # Reminder, this is under User Controls
0x00980900: 100;
```

Now, contrary to the detector type of settings, the User and Camera controls are quite modular.

The reason for this is that all values for all settings are a type of int, meaning that as long as the id is present, any setting can be changed. *So even if your specific camera has less or more settings than another camera, you can still add and remove settings easily.*

Example for Camera settings

```
[Camera] # Camera exposure
0x009a0901: 1;
```

> **Important note, ids between systems will be the same. Brightness id is the same between all cameras. The only differences between cameras will be in Camera controls.**

## Large example
```
[User]
0x00980900: 133; # Brightness
0x00980901: 0; # Contrast

[Camera]
0x009a0901: 0; # Auto Exposure
0x009a0902: 160; # Exposure Time

[Detector]
N_THREADS: 4;
REFINE_EDGES: 0;
```
