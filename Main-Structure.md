**Content:**
- [Main Structure](#main-structure)
- [Configuration](#configuration)
- [ini-File](#ini-file)
    - [Environment `debug`](#env:debug)

---

# Main Structure
The *activity diagram* of the main function looks like that:

![Activity Diagram Main Function](img/Act_Main_Function.png)

- First the core peripherals like the **PLL** and **SysTick** timer are initialized.
- Then every task registers its **IPC** memory and queue items.
- After every **IPC** item is registered, the tasks get the pointer to the items they need for execution.
>Refer to [IPC](ipc) for more information about this concept.
- Then other peripherals are initialized. These are mostly tasks which do not use the *arbiter* yet.
- Before entering the *main loop* the *scheduler* is initialized and the schedule is created. 
>Refer to [Scheduler](scheduler) for more information about the scheduling.
- During the *main loop* the task groups are executed according to the schedule. There are currently **three** task groups active. The order in the *main loop* defines the **priority** of the task groups. </br> &rarr; First one takes the highest priority.

# Configuration
The specific configuration for your actual hardware is done in [oVario_Framework.h](../../blob/VSCode/include/oVario_Framework.h). You can set these values:
- **SDIO_4WIRE**: Whether to use the 4-wire mode of the SD-Card.
- **SOFTSWITCH**: Whether the *soft switch* is installed in your model.

Comment them out when you do not want to use the option.
>This will be moved to the *ini File* in the future.

# ini-File
The *ini file* sets the compile environment and compile tools for compiling the firmware. I recommend the excellent [documentation of *platformio*](https://docs.platformio.org/en/latest/) for more information.

## `env:debug`
> Currently only the `disco_f407vg` board does support the `spl` framework. :point_up:

|Property|Value|Adjustable|Description|
|---|:---:|:--:|---|
|`platform`|`ststm32`|:x:|Sets the general micro controller family which is used.|
|`board`|`disco_f407vg`|:x:|Sets the specific micro controller type.|
|`board_build.f_cpu`|`168021840UL`|:heavy_check_mark:|Defines `FCPU`. Change it here!|
|`framework`|`spl`|:x:|The vendor library to use.|
|`upload_port`|`usb`|:x:|The upload port for the st-link.|
|`upload_protocol`|`stlink`|:x:|The st-link is used to upload the firmware.|
|`build_type`|`debug`|:x:|We are building in *debug* configuration.|
|`build_flags`|`-DARM_MATH_CM4`|:x:|Additional Build Flags: Use the math library of the *Cortex M4*.|
