# Camera Code
As per usual with C & C++ projects, the camera.h has declarations for functions and macros. camera.c has the actual code

**Most info can be found on the v4l2 docs**

[v4l2 docs](https://www.kernel.org/doc/html/v4.9/media/uapi/v4l/v4l2.html)

## Finding the device and initializing the camera.
In order to open and use the camera you must find it's device name

Run `ls /dev/` then look for a `/dev/video0`. This is your device, this is the name used by default and is the built-in name for the code. If you have
two cameras plugged in then the camera you will use will either be video0 or video2. (This naming scheme is used exponentially for however many cameras
are plugged in, video1 is NOT used for input.)

*If the device is NOT /dev/video0 then go into the code and change it under the variable* `*dev_name`.

### Opening the camera
The function ```C
             init_cam(char *dev_name)
             ``` returns an int, this int is the file descripter (fd) and is used by the program to keep track of the device
as a file. 

To actually open the camera: `v4l2_open(dev_name, O_RDWR | O_NONBLOCK, 0);` 

**This is already taken care of for you in the `init_cam()` only change if needed!**

## Set camera settings
The function `set_cam_settings()` sets cam settings. The settings should already be tuned to the camera and it's capabilities. However, the parameters of 
the function allow you to change width, height, and pixelformat. Look at camera.h.

*For more info on formats:* [v4l2](https://www.kernel.org/doc/html/v4.9/media/uapi/v4l/pixfmt.html)

The settings are set with the ioctl call `VIDIOC_S_FMT`. In code: `xioctl(fd,VIDIOC_S_FMT,&fmt)` (&fmt is format struct)
