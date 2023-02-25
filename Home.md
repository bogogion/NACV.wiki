# FRC 3824 2023 Computer Vision module
This code was written in C with video4l2, apriltag, and libv4l. This wiki documents the entirety of the project.

## Other Pages
* Important Guides
    * [Quick Start](https://github.com/bogogion/NACV/wiki/quick-start)
    * [Install Guide](https://github.com/bogogion/frc-2023-cv/wiki/install)
    * [Config Guide](https://github.com/bogogion/frc-2023-cv/wiki/config)
    * [Server Guide](https://github.com/bogogion/NACV/wiki/server-info)
* Code Overview
    * [camera.h quick synopsis](https://github.com/bogogion/frc-2023-cv/wiki/camera-code) 

## General Info
Project made with 

[AprilTag](https://github.com/AprilRobotics/apriltag)

[libv4l](https://github.com/philips/libv4l) 

Quick overview

* Camera Code
    * Ran on Raspberry Pi
    * Camera handled in camera.c 
    * Written in C using v4l2
    * Captures data and directly inputs it into AprilTag
* Processing
    * 3 methods
    * Used to replace the processing done by AprilTag for pnms
    * Simple rgb24 to greyscale converter
    * Stride generation
    * `image_u8` creation (for detector)
* Math
    * Handles distance calculations
    * Handles autonomous scoring
* Main
    * Mainloop
    * Handles detections returned from camera.c
* Server
    * Uses UDP
    * Sends live data from Pi to RoboRIO
* Robot Code
    * Ran on RoboRIO
    * Written in Java using WPIlib
    * Moves the robot based of calculations given by the PI

