# config.h
> For an example on how to create a config see [config](https://github.com/bogogion/NACV/wiki/config)

```c
enum class_state{USER,CAMERA,DETECTOR}
```
*Enum list for current config class*

```c
void set_settings_from_config(char *pathname, apriltag_detector_t *td)
```
| Param | Desc |
| --- | --- |
| Function | Read from config file and apply settings |
| char *pathname | file path to config file |
| apriltag_detector_t *td | detector reference in order to change detector settings

```c
int set_apriltag_setting(apriltag_detector_t *td, char *setting_name, char *value)
```
*Set AprilTag based setting, called internally from set_settings_from_config*

*Return*

* Returns 1 for success
* Returns -1 if the setting could not be applied, usually means the setting name is wrong

*Params*

* `apriltag_detector_t *td` reference to detector
* `char *setting_name` name of setting to be changed
* `char *value` value of setting, gets converted to either float or int
