**Content:**
- [**Basic Principle**](#basic-principle)
    - [Task Groups](#task-groups)
    - [Executing the Schedule](#executing-the-schedule)
- [**Scheduler Data**](#scheduler_data)
    - [Struct *OS*](#struct-os)
    - [Keeping Time](#keeping-time)
- [**Overview of Timing**](#overview-of-timing)
    - [Complete Overview](#complete-overview)
    - [Detailed Look](#detailed-look)

---

# Basic Principle
## Task Groups
To keep the number of tasks for the scheduler low, the different single tasks are grouped into **task groups**. Every task group has its own schedule. The current groups and their members are:
|**TASK_GROUP_AUX**|**TASK_GROUP_CORE**|**TASK_GROUP_BACKGROUND**|
|---:|---:|---:|
|`Schedule = 1ms`|`Schedule = 100ms`|`Schedule = 100µs`|
|sdio_task|datafusion_task|md5_task|
|igc_task|vario_task|i2c_task|
|ms5611_task|system_task| |
|bms_task|sound_task| |
| |gui_task| |
| |gps_task| |


>In the following a *task* refers to a **task group**!
## Executing the Schedule
The scheduler is based on individual software counters for each task. The counters have an initial value which represents the loop rate of the corresponding task. When the scheduler runs, it decreases the counter of each task by one tick. When a task counter reaches *zero*, the corresponding task is allowed to run. For that the *run flag* of the task is set and the task counter is reset with the initial value of the schedule. The activity diagram of this function can be seen here:
![Activity Diagram of Scheduler](img/Activity_Run_Scheduler.png)

To achieve the periodic behavior of the scheduler, the `run_scheduler()` function has to be called **periodically**. This can be done directly inside the *main function* after each *SysTick* or in the interrupt handler of the *SysTick* timer or any other timer. The interrupt based approach offers a more repeatable and jitter free behavior.

The *run flag* is set asserted as long as the corresponding task reads the flag and executes. The read is performed by calling `run()`. This functions returns *zero* when the task is **not** allowed to run. When the task **is** allowed to run, it returns *one* and clears the flag. The clearing of the flag signals, that the task did execute.

The reason why the *run flag* stays asserted after the task counter reached *zero* is to make sure that once a task is allowed to run it will be one of the next tasks to be executed. Some tasks may take longer to execute than the loop rate of another task. When the *run  flag* does not stay asserted, the execution of the faster task could be missed when not asserting the *run flag* until the task started executing.
> Because slower tasks **have** to wait for faster tasks, there can be some jitter in the scheduling. **But no** task will execute faster :zap: than its schedule.

# Scheduler Data
## Struct *OS*

The *os struct* of type `schedule_t` contains the relevant information to perform the scheduling. It is defines as a `volatile`, so that it can be accessed within an interrupt routine.
|Entry|Size|User Accessible|Description|
|---|:---:|:---:|---|
|active|NUM_TASKS|:x:|Array with flag whether the task should be executed at all.|
|flag|NUM_TASKS|:x:|Array with flag when task wants to run.|
|timer|NUM_TASKS|:x:|Array with timers for each task.|
|schedule|NUM_TASKS|:x:|Array with the timer reload value of each task, determines the rate the tasks are executed.|
|loop_ovf|-|:x:|Indicates when one task was started, when the loop time was already over.|

The define `NUM_TASKS` defines the number of tasks the scheduler tracks. :information_desk_person: You should adjust this number to the actual numbers of tasks you have to save memory. After all, the scheduler is also intended for small 8-bit microcontrollers.
>The timers/task counters are only **16 bit** to save memory, so the *dynamic range* between the shortest and longest possible task rate is limited!

## Keeping Time
**Or: ALL of the Defines** :sweat_smile:

There is a define structure within the framework, which couples the [arbiter](arbiter) and scheduler together. So that the *arbiter* knows the timing of the scheduler and can perform waits based on this timing. For the timing there are two timescales:
- **SysTick**: This is the time period the *SysTick* timer sets the *SysTick* flag or executes the interrupt handler.
- **TaskTick**: This is the time period of the rate a task is executed.

When the arbiter performs a wait, the wait time is defined as a multiple of *TaskTick*. The duration of one *TaskTick* itself is defined as a multiple of *SysTick*. The arbiter itself does **not** know how long both *ticks* are. So when you want to wait an absolute amount of time you have to convert this time to *TaskTicks* using the *schedule* of the task.

There are two macros to convert this absolute time to *TaskTicks*, one for **ms** and one for **µs**:
```c
//Calculate waiting times -> Wait time can only be a multiple of the scheduled time
#define US2TASKTICK(time,task_schedule)  (unsigned long)((time)/(task_schedule))
#define MS2TASKTICK(time,task_schedule)  (unsigned long)((time*1000)/(task_schedule))
```

The :watch: `time` input of the macro is the absolute time in ms/µs. The `task_schedule` is the schedule of the task and is defined in *oVario_Framework.h*:

```c
//Tell each task which loop time it has
#define LOOP_TIME_TASK_MS6511    ((SCHEDULE_1ms)*SYSTICK)
#define LOOP_TIME_TASK_SDIO      ((SCHEDULE_1ms)*SYSTICK)
#define LOOP_TIME_TASK_BMS       ((SCHEDULE_1ms)*SYSTICK)
#define LOOP_TIME_TASK_I2C       ((SCHEDULE_100us)*SYSTICK)
#define LOOP_TIME_TASK_IGC       ((SCHEDULE_1ms)*SYSTICK)
```
>You have to make sure that the schedule assigned here **does match** the actual assignment of the schedule in the *main* function.

The used schedules in the *loop times* of the task are derived from the desired loop time of the task and the *SysTick* define:
```c
//Define Schedule of task groups in us
#define SCHEDULE_100us      100/SYSTICK
#define SCHEDULE_1ms        1000/SYSTICK
#define SCHEDULE_100ms      100000/SYSTICK  
#define SCHEDULE_1s         1000000/SYSTICK      
```
These defines are also used to set the actual schedule of the task when initializing the scheduler in the *main* function:
```c
//***** initialize the scheduler *****
init_scheduler();
schedule(TASK_GROUP_BACKGROUND, SCHEDULE_100us);//run background task every 100us
schedule(TASK_GROUP_CORE, SCHEDULE_100ms); 		//run core task every 100ms
schedule(TASK_GROUP_AUX,  SCHEDULE_1ms);		//run aux task every 1ms
```

With all that knowledge :mortar_board: now, you can understand how to set a wait time of *10 ms* in the example of the *i2c_task*:

```c
task_i2c.wait_counter = MS2TASKTICK(10, LOOP_TIME_TASK_I2C);
```

# Overview of Timing
In the following the concept of the scheduler is demonstrated by looking at concrete timing diagrams of the *joVario* itself.
> :point_up: Tasks **have** a priority in which they are executed. It is the order of which the *run flags* are evaluated in the *main* function. In the following diagrams, the upper task has the highest priority and the lowest task has the lowest priority.

## Complete Overview
This diagram gives an complete overview of the whole timing of the *joVario*. The three task groups are shown. Each task is represented with two states:
- **Active**: The task is executing and taking cpu time.
- **Idle**: The task is not executing and waits for its next period.

![Complete Timing Diagram](img/Timing_Scheduler_Complete.png)

You can see in the diagram, that only one task can be active at the same time. After all, we do not have a multi-core processor (yet :smirk:). Every task is executed with its scheduled period. The timescale of the diagram is quite large compared to the fastest scheduled task. That is why the task **BACKGROUND** is shown constantly transitioning between *Active* and *Idle* to indicate its fast loop rate. The task **AUX** is shown "scaled" down to demonstrate the periodicity of a scheduled task.

The **CORE** task does need over 10 ms of computing time. The other task are halted during that period. As soon as the **CORE** task is finished, the other tasks resume their operation. This mechanism introduces jitter in the execution rate of faster tasks, as can be seen with the task **BACKGROUND**.

## Detailed Look
To better so whats going on with fast and slow task, the following diagram takes a closer look at the timing:

![Detailed Timing Diagram](img/Timing_Scheduler_Detail.png)

Here, every task is drawn with its true schedule. The task **BACKGROUND** is again scheduled very fast, that is why it is shown transitioning constantly from *Active* to *Idle*. 

In this diagram, the execution time of the task **AUX** is shown more realistically. During the execution of the task, the command sequences of the active commands change. This changes the cpu time the task needs to finish its execution. This varying execution time of the task is represented in the diagram. You can see how this jitter in the execution time affects the periodicity of the task **BACKGROUND**. The task does always execute when it can, but it has to wait for tasks with higher priority to finish first.

>Tasks with high priority and a short idle time (meaning a too fast loop rate) can block the whole scheduler!