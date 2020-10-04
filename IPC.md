**Content:**
- [Initialization Procedure](#ipc-initialization-procedure)
- [Messaging Procedure](#ipc-messaging-procedure)
- [Overview of Registered Items](#ipc-overview-of-registered-items)
    - [Memory](#registered-memory)
    - [Queues](#registered-queues)

---

# IPC Initialization Procedure
The tasks which use the **IPC** should have two functions dedicated for initializing the **IPC**:
- `xxx_register_ipc()`:

    Here all memory items and queues of the task **itself** are registered for **IPC** using their *dids*. The task struct for the *arbiter* has to be initialized here. You can also initialize the value of other variables here.

>**All IPC items are registered before they are read!**
- `xxx_get_ipc()`:

    Here all the **IPC** items of other tasks are read from the **IPC** using their *dids*. Because all other items are registered before calling this command, you can be sure that the item already exists in the **IPC** when accessing the *did*.

# IPC Messaging Procedure
The tasks of the *arbiter* use the **IPC** command queues to call other tasks and to manage the semaphores. The procedure goes as follows:
1. Push the command in the **IPC** queue of the target task.
2. The task is now in *halt* mode until the called task is finished.
3. The called task evaluates the command request and remembers the **did** of the task which called the command.
4. When the called task is finished, it pushes the `cmd_ipc_signal_finished` flag in the queue of the calling task along with an optional *return value*.
5. The calling task evaluates the flag and resumes execution.
>The evaluation of the semaphores in the tasks itself is explained in the [Arbiter](arbiter).

This is the sequence diagram of the process:


![Sequence Diagram IPC Messaging](img/Sequence_IPC_Message.png)

When a task pushes **multiple commands** to other tasks, it waits until it received the return flags from **all** called tasks before it resumes execution.

The return message `cmd_ipc_outta_time` signals that the called task timed out if it has the timeout capability. The calling command then can act upon this information.

You can also call multiple other tasks via this way. Here is a more elaborate example of the *IGC task* when it creates the header of the log file:

![Sequence Diagram IGC Create Log](img/Sequence_IGC_CreateLog.png)


# IPC Overview of Registered Items

The following tables give an overview of which memory and queues are registered for **IPC**.
Memory items additionally have the information where they are called by **IPC**.

## Registered Memory

Memory which is registered but not used in other tasks is crossed out.
|dID|Type|Registered in|Referenced by|
|---|---|---|---|
|did_SYS|`SYS_T`|*oVario_Framework.c*|*sdio.c* <br/> *gps.c*|
|did_MS5611|`ms5611_T`|*ms5611.c*|*datafusion.c* <br/> *gui.c*|
|~~did_LCD~~|~~`uint32_t`~~|~~*DOGXL240.c*~~||
|did_DATAFUSION|`datafusion_T`|*datafusion.c*|*gui.c* <br/> *vario.c* <br/> *igc.c*|
|did_BMS|`BMS_T`|*bms.c*|*oVario_Framework.h* <br/> *gui.c*|
|did_GPS_DMA|`uint32_t`|*gps.c*||
|did_GPS|`GPS_T`|*gps.c*|*datafusion.c* <br/> *gui.c* <br/> *igc.c*|
|did_SDIO|`SDIO_T`|*sdio.c*|*oVario_Framework.h* <br/> *gui.c* <br/> *igc.c*|
|~~did_DIRFILE~~|~~`FILE_T`~~|~~*sdio.c*~~|  |
|did_FILEHANDLER|`FILE_T`|*sdio.c*| *igc.c* (Pointer address is called once...) |

## Registered Queues

|dID|Elements|Type|Registered in|
|---|:---:|---|---|
|did_SOUND|5|`T_command`| *sound.c*|
|did_BMS|20|`T_command` | *bms.c*|
|did_SDIO|5|`T_command` | *sdio.c*|
|did_GUI|20|`T_command` | *gui.c*|
|did_VARIO|20|`T_command`| *vario.c*|
|did_IGC|5|`T_command`| *igc.c*|
|did_MD5|5|`T_command`|*md5.c*|
|did_I2C|10|`T_command`|*i2c.c*|
|did_MS5611|5|`T_command`|*ms5611.c*|
|did_SYS|5|`T_command`|*oVario_Framework.h*|