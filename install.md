# Install Guide

For installation on a Raspberry Pi (or any arm/x32 bit devices) you'll need to install the libraries on that device and compile (unless you install Apriltag
and libv4l2 for 32 bit.)

# Manual Install

## Getting the repo
Clone the repo by running

`git clone https://github.com/bogogion/nacv`

## Installing AprilTag
Download the latest AprilTag release from their github

**Make sure you download the LATEST release, as the old version accessible by git clone have memory leak problems. This was recently fixed**

Download the repository and unzip it. Once inside the repository run

```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target install
```

### Note
You may have to move the library objects (`*.so`) to /usr/lib/ manually.

Command:

`sudo cp *so* /usr/lib/`

## Installing libv4l2
Go into `/lib/libv4l/` and run `make`. Then copy the shared objects from `libv4l2` and `libv4l2convert` into /usr/lib/

**You may optionally download `v4l2-ctl` or `v4l-utils` to install the library**

# Compiling and Running the camera
*Reminder, the code WILL NOT RUN without a camera plugged in. Without a camera you will get a bad file descriptor error*

Run:

`sudo make install` to install globally, to install locally run `make`

To run camera run `nacv`
