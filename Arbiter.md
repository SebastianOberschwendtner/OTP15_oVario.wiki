**Content:**
- [Task Struct](#task-struct)
    - [General Structure](#general-structure)
    - [Initializing the Task](#initializing-the-task)
- [Command Structure](#command-structure)
    - [Calling Commands](#calling-commands)
    - [Setting Arguments](#setting-arguments)
    - [Getting Arguments](#getting-arguments)
    - [Allocating Memory](#allocating-memory)
- [Task Structure](#task-structure)
- [Timeout](#timeout)

---

The arbiter is used to manage the commands within one task **<ins>without</ins>** blocking of the main function. Every command is divided into **sequences** to achieve this behaviour. The command performs its action until it needs to wait for another task or command to finish. Only when the "wait" is over it goes to the next sequence.

A task is one source file. </br>
**For Example:** Everything within `i2c.c` is part of the **i2c-task**. 

# Task Struct
## General Structure
The task struct is the central element the arbiter uses to manage the tasks. The elements of the struct are:
|Entry|Size|User Accessible|Description|
|---|:---:|:---:|---|
|active_command| - |:x:|The active command in the queue.|
|command|TASK_QUEUE|:x:|The command queue of the task.|
|sequence|TASK_QUEUE|:x:|The sequence queue for the commands.
|argument_pointer|TASK_QUEUE|:x:|The queue for the argument pointer of each command.|
|stack_pointer|TASK_QUEUE|:x:|The memory stack pointer for each command.|
|narg_in_stack|TASK_QUEUE|:x:|How many arguments are allocated for each command in the queue.|
|return_value|TASK_QUEUE|:x:|The return value of each command in the queue.|
|argument_stack|ARG_STACK_SIZE|:x:|The argument memory for *call-by-value*|
|stack|STACK_SIZE|:x:|The memory stack of the task.|
|allocated_arg| - |:x:|The total number of allocated arguments in the argument stack.|
|allocated_stack| - |:x:|The total number of allocated memory in the stack.|
|wait_counter| - |:heavy_check_mark:| Defines the wait time of the task when set.|
|halt_task| - |:x:| Used to count the semaphores.|
|local_counter| - |:heavy_check_mark:|A quick counter without the need to allocate memory.|
|timeout| - |:x:|Used to check whether the task timed out.|

The table entry *User Accessible* means that you can directly access the entry of the struct within the task. Non-accessible values can/should only be accessed by the arbiter functions.

The current defined sizes are:
- **TASK_QUEUE:** 6
- **ARG_STACK_SIZE:** 12
- **STACK_SIZE:** 16
>Sizes are multiples of `unsigned long`/4 bytes

## Initializing the Task
Before the *arbiter* can work properly, the task struct has to be initialized:
```c
//Initialize task struct
arbiter_clear_task(&task_xxx);
arbiter_set_command(&task_xxx, CMD_IDLE);
```
- The task struct has to be defined as a global variable in the task.
- You can set a different initial active command than *CMD_IDLE*.

# Command Structure

Here you can see the basic command structure to be used with the arbiter:

![Act_Generic_CMD.png](img/Act_Generic_CMD.png)


In the beginning of the command you can get the arguments of the command and allocate memory. These steps are optional, but if you use them they have to be called outside of the `switch-case` which follows. Either of these functions return a pointer which points to the desired value.

**Important:** *Arguments* and *allocated memory* can only be accessed via dereferencing the pointer!

The current sequence of the command is selected by a `switch-case` structure. The **first** sequence of the structure **<ins>must always</ins>** be the symbol `SEQUENCE_ENTRY`. This sequence is defined within the arbiter library and is the *default* sequence when entering a new command. Accordingly, the last sequence of the command **<ins>must always</ins>** be the symbol `SEQUENCE_FINISHED`. It is used within the arbiter to manage commands which are waiting for this command.

In between the command can have as many sequences as needed. Be aware that the symbol `SEQUENCE_FINISHED` is defined as **255**. So the maximum number of custom sequences is **254**. :information_desk_person: Although you could restart the numbering of the sequences for every command in each task, I recommend to use unique sequence numbers within one task to be able to reuse sequences in different commands.

## Calling Commands
There are two ways to call other commands within one command:

- Call-by-Reference: Call a function and only give **one** pointer as argument
- Call-by-Value: Call a function and give **multiple** arguments as values

You can call other commands within one command. You can call the *calling-function* multiple times. Upon the first call, it activates the desired command. When returning to the initial command, the *calling-function* does not invoke the function again, but returns 0 or 1, when the desired command was successful or not.

Every command also returns a **return-value**, which can be accessed by the calling command.

The call type of every command is specified in the **comment header** of the command. It tells you the type and number of arguments and defines the **return-value**. Here you can see an example header:
```c
/**
 ***********************************************************
 * @brief Set the state of a cluster, writing the FAT.
 ***********************************************************
 *  
 * @param l_cluster Number of cluster which should be updated.
 * @param l_state New state of the cluster
 * @param l_databuffer Buffer for data.
 * @return none
 * 
 * @details call-by-value, nargs = 3
 ***********************************************************
 */
```
The command has 3 arguments. *Argument[2]* is a pointer, to be more precise it is the **actual address** of where the pointer is pointing to. It gets a bit tricky when passing pointers via call-by-value, but it is manageable. :wink:

## Setting Arguments

#### call-by-value 
There is a global argument pointer `unsigned long* args` defined within each task to call functions. Here you can see how the example command is called by other commands:
```c
//Allocate and set the arguments of the called command
args = arbiter_allocate_arguments(&task_sdio, 3);
args[0] = *l_current_cluster;
args[1] = *l_state_cluster;
args[2] = (unsigned long)filehandler->buffer;

//Call the set cluster command
if (arbiter_callbyvalue(&task_sdio, SDIO_CMD_SET_CLUSTER))
{
    //Do something when SET_CLUSTER is finished.
}
```
First you have to allocate the number of arguments the called command needs. *Argument[0]* and *Argument[1]* are the values of the local variables/pointers. *Argument[2]* is a reference/pointer and its **absolute Address** is passed as an `unsigned long` variable. (Otherwise the compiler complains, because it implicitely casts the address value...)

#### call-by-reference
The call by reference in itself is more straightforward. You tell the arbiter directly the reference/pointer when calling the next command.

## Getting Arguments
#### call-by-value
When a command reads its arguments, it gets the starting pointer of its argument stack. The command <ins>**must**</ins> to know by itself how many arguments it requires! Here is the example how the example command reads its arguments:
```c
//Get input arguments
unsigned long *l_cluster    = arbiter_get_argument(&task_sdio);				//Argument[0]
unsigned long *l_state      = l_cluster + 1;	    					//Argument[1]
unsigned long *l_databuffer = (unsigned long *) arbiter_get_reference(&task_sdio, 2);	//Argument[2]
```

- `Argument[0]`: 
    
    Here the pointer just gets the starting address of the argument stack. Its value can be accessed via dereferencing the pointer.

- `Argument[1]`:

    The next argument in the argument stack is the **starting address + 1**. You could call the arbiter function again, or just use the already existing pointer.

- `Argument[2]`:

    This argument is a reference/pointer which was passed via *call-by-value*. To make things a bit easier, there is a function within the arbiter, which returns a `void` pointer to the desired argument. this pointer then has to be casted to the desired pointer type.

>The argument stack is **cleared** when the `arbiter_callbyvalue` returns 1 in the calling command.

#### call-by-reference
When the function is called by *call-by-reference*, you simply use the pointer which is returned by the *get-argument* function.

## Allocating Memory
Allocating memory is very similar to allocating arguments. When allocating memory with the *malloc* function, you get the pointer to the beginning of the allocated memory.

When allocating multiple elements, you use the first returned pointer to get the address of the following allocated memory:
```c
//Allocate memory
unsigned long* pl_value = arbiter_malloc(&task_i2c,2);
unsigned char* pch_rx_buffer = (unsigned char*)(pl_value+1);
```
- Two elements of the *stack* are allocated for the command.
- `pl_value` contains the begin address of the allocated memory.
- `pch_rx_buffer` is located at `pl_value + 1` and casted to the correct type.

>When calling `arbiter_return` the allocated memory is **automatically freed**.

# Task Structure

The structure of a generic task can be seen here:

![Act_Generic_Task.png](img/Act_Generic_Task.png)

- First, the task checks the **IPC** command queue for received semaphores. Depending on the behaviour of the task - interruptable or non-interruptable - it only checks for finished signals or additionally sets the active command.
- After the **IPC** is checked, the task checks whether a commands wants to wait s specific number of task calls. When the counter is **not** 0, the wait is **not** over and the wait counter is **decreased**. The wait is over when the counter reaches 0. 
> This means the task can only wait for multiple number of loop times of the task.

- When no wait is ongoing, the task checks, whether it waits for any other tasks to finish. Here the principle of *semaphores* is used. When a command calls another task it adds the **dID** of the target task to `Halt Task`. As long as `Halt Task` is **not** 0, the task is waiting for another task. When the other task is finished, it signals via **IPC** that it is finished. The halted task checks the **IPC** queue for this signal and subtracts the **dID** of the received signal from `Halt Task`. Only when every called task is finished, `Halt Task` is 0 and the task itself can execute.
- When the task executes, the arbiter checks which command is active and performs the command actions. Every task **<ins>must always</ins>** have a idle command defined by `CMD_IDLE`. This is the *default state* of the arbiter when **no** command is active. For **non-interruptable** tasks only, the idle command sets the new active commands received by **IPC**.

> When you directly call a command using the arbiter when checking the **IPC** commands, you should clear the sequence states of the task via `arbiter_clear_sequence()` to make sure that the arbiter really executes the task.

- After the sequence of the active command is finished, the task can check for errors and set the state or active command accordingly.

# Timeout
When a task should track whether it timed out or not, you have to do the following things:
- when initializing the task, you have to define a timeout value as a multiple of the task calls. 
- You can use the **macro** of the *scheduler* to convert a desired time in *ms* or *µs* to so-called *task ticks*.
```c
//Set the timeout to 100ms task calls
arbiter_set_timeout(&task_i2c, MS2TASKTICK(500,LOOP_TIME_TASK_I2C)); 
```
- Reset the timeout in the *idle* command.
```c
//Reset the timeout counter
arbiter_reset_timeout(&task_i2c);
```
- In *check for errors* the timeout is evaluated. &rarr; Do something when the task timed out.
```c
//timeout error
if (arbiter_timed_out(&task_i2c))
	i2c_error = 1;	
```