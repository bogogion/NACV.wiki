# Install Guide

For installation on a Raspberry Pi (or any arm/x32 bit devices) you'll need to install the libraries on that device and compile (unless you install Apriltag
and libv4l2 for 32 bit.)

# Manual Install

## Getting the repo
Clone the repo by running

`git clone https://github.com/bogogion/frc-2023-cv`

## Installing AprilTag
Clone the AprilTag repo (further support and install instructions avaiable on the repo)

`git clone https://github.com/AprilRobotics/apriltag`

Once inside the repository run

```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target install
```

### Note
You may have to move the library objects (`*.so`) to /usr/lib/ manually.

Command:

`sudo cp *.so /usr/lib/`

## Installing libv4l2
Go inside the `frc-2023-cv` repo you cloned. Inside will be `/lib/` which include `/lib/libv4l`

Go into `/lib/libv4l/` and run `make`. Then copy the shared objects from `libv4l2` and `libv4l2convert` into /usr/lib/

# Compiling and Running the camera
*Reminder, the code WILL NOT RUN without a camera plugged in. Without a camera you will get a bad file descriptor error*

Run:

`sudo make install` to install globally, to install locally run `make`

To run camera run `detector_camera`

# Release Install
Download the newest release binary (for either x64 or x32, 32 bit for raspberry pi)

To install globally run

`sudo cp detector_camera /usr/bin/`

To run camera run `detector_camera`
