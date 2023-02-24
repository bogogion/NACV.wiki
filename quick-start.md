# Quick Start Guide

## Installation

*For more info, see* [*install*](https://github.com/bogogion/NACV/wiki/install)

### Install AprilTag

`git clone https://github.com/AprilRobotics/apriltag`

Then run inside the repo

```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target install
```

### Install libv4l
Either install v4l-utils (*package name will vary between systems*) or install the library from the lib/ folder

**Via lib/**

Inside `lib/libv4l/` run `make`

Then go into both `libv4l2` and `libv4lconvert` and copy all the .so files into /usr/lib

`sudo cp *so* /usr/lib`

### Install NACV
Once in the NACV repo go to `src` and run `make install`

This will install globally and initialize default settings in `~/.config/NACV/cam.camcfg`

For local installation/testing run just `make`

## Config

*See* [*config*](https://github.com/bogogion/NACV/wiki/config)

## Usage
Run `nacv` to start, or you can optionally run `nacv -d` for debug images in the working directory

Once nacv starts it will be sending packets over UDP over port 5805

*See* [*server*](https://github.com/bogogion/NACV/wiki/server-info)
