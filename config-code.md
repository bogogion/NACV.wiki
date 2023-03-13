# config.h
> For an example on how to create a config see [config](https://github.com/bogogion/NACV/wiki/config)

```c
enum class_state{USER,CAMERA,DETECTOR}
```

*Enum list for current config class*

| Enum | Desc |
| --- | --- |
| Use | Used for setting the controls, they are usually the corresponding class in the config |
| USER | User class controls |
| CAMERA | Camera class controls |
| DETECTOR | Detector settings |

```c
void set_settings_from_config(char *pathname, apriltag_detector_t *td)
```
| Param | Desc |
| --- | --- |
| Function | Read from config file and apply settings |
| `char *pathname`| file path to config file |
| `apriltag_detector_t *td` | detector reference in order to change detector settings

```c
int set_apriltag_setting(apriltag_detector_t *td, char *setting_name, char *value)
```
| Param | Desc |
| --- | ---|
| Function | Set AprilTag based setting, called internally from `set_settings_from_config` |
| `apriltag_detector_t *td` | Reference to detector |
| `char *setting_name` | Name of setting to be changed |
| `char *value` | Value of settings, gets converted to either floar or int |

| Return | Meaning |
| --- | --- |
| -1 | Setting could not be applied, usually meaning wrong setting name |
| 1 | Success |
