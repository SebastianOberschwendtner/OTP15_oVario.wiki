**Content:**
- [Task Overview](#task-overview)
- [Measured Timing](#measured-timing)
- [Task Specification](#task-specification)
    - [*ms5611_task*](#ms5611_task)
---
# Task Overview
|Task|Selftime|Loop Rate|
|---|:---:|:---:|
|sdio_task|50 µs|1 ms|
|ms5611_task|10 µs|100 ms|

# Measured Timing
![Measured_Timing.png](img/Measured_Timing.png)

# Task Specification
## *ms5611_task*
|Command|Called Commands| Self Sequences | Total Sequences|
|---|---|:---:|:---:|
|ms5611_init()|-|10|10|
|ms5611.idle()|ms5611_get_pressure()|2|9|
|ms5611_get_temperature()|-|3|3|
|ms5611_get_pressure()|ms5611_get_temperature()|4|7|