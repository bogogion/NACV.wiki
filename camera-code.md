# camera.h synopsis
**Most info can be found on the v4l2 docs**

[v4l2 docs](https://www.kernel.org/doc/html/v4.9/media/uapi/v4l/v4l2.html)

For extra device options and formats libv4l is used. A copy is included in the
repo.

```c
enum buf_types
{MMAP,USERPTR};
```
Enum class for current memory type, changed by using either `-m` or `-u`

```c
struct buffer{
    void   *start;
    size_t length;
};
```
This is a buffer used to store data from the stream.

```c
void xioctl(int fd, int request, void *arg)
```
Use this function instead of ioctl for all device calls when using libv4l.

**NOTE: ALWAYS use xioctl as it also has error handling**

```c
void init_mmap()
```
Creates the memorymap. A memorymap maps the file (`/dev/video0`) into memory for quick i/o.

```c
void init_userp(unsigned int buffer_size)
```
Starts the userpointer buffer, buffer size is WIDTH * HEIGHT * 3

```c
void set_cam_settings(int width, int height, int pformt)
```
This function is called internally in `init_cam`. Please do not call this function
unless needed.
* `width`   = camera width
* `height`  = camera height
* `pformat` = Is the pixel format. See v4l2 documentations for all avaiable. Current
default is `V4L2_PIX_FMT_RGB24`

```c
int init_cam(char *dev_name, int width, int height)
```
Opens and sets the camera format (uses `set_cam_settings`)
* `*dev_name` = device name. Should be `/dev/video0` and is set that by
default in the code. If that doesn't work do `ls /dev/ | grep 'video'` and try
one of the results.
* `width` = width of camera (in px)
* `height` = height of camera (in px)
* Returns `int fd` which is your file descriptor. Don't lose this!!
```c
void start_stream(int fd)
```
Starts the stream. In order for this function to work make sure the camera is
initialized and the memory map has been initialized.
* `fd` = file descriptor used for ioctl calls. Returned by `init_cam`

```c
void close_cam(int fd)
```
This function not only disables the stream but also deallocates the buffers and
closes camera. Use this function LAST. **ALSO MAKE SURE THIS FUNCTION IS RUN SINCE IT UNMAPS THE BUFFERS** 

*There is a warning when the camera is properly closing*

* `fd`       = File descriptor

```c
int init_everything(int width, int height, char *dev_name)
```
Initializes everything in order, including settings, opening the camera, and memory-mapping.
* `width` = camera width
* `height` = camera height
* `dev_name` = device name
