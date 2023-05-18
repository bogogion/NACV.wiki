# Install Guide

> For installation on a Raspberry Pi (or any arm/x32 bit devices) you'll need to install the libraries on that device and compile (unless you install Apriltag
and libv4l2 for 32 bit.)

# Manual Install

## Installing AprilTag
Download the latest AprilTag *release* from their github

**Make sure you download the LATEST release, as the old version accessible by git clone has memory leak problems. This was recently fixed**

Download the repository and unzip it. Once inside the AprilTag repository run

```shell
cmake -B build -DCMAKE_BUILD_TYPE=Release
sudo cmake --build build --target install
```

> You might have to move the shared library objects to /usr/lib manually, to do that run
```shell
sudo cp build/*so* /usr/lib/
```
## Installing libv4l2
Go into `/lib/libv4l/` then run

```shell
make
sudo cp libv4l/libv4l2/*so* /usr/lib
sudo cp libv4l/libv4l2convert/*so* /usr/lib
```

> **You may optionally download `v4l2-ctl` or `v4l-utils` to install the library**

# Compiling and Running the camera
*Reminder, the code WILL NOT RUN without a camera plugged in. Without a camera you will get a bad file descriptor error*

Run:
```shell
make install
```

To run camera run `nacv`
