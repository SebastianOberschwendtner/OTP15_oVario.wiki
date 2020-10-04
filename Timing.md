**Content:**

- [Task Overview](#task-overview)
- [Measured Timing](#measured-timing)
    - [Timing of Task Groups](#timing-of-task-groups)
    - [Timing with Buses](#timing-with-buses)
- [Task Specification](#task-specification)
    - [*ms5611_task*](#ms5611_task)

---

# Task Overview
|Task|Max. Self Time|Loop Time|
|---|---:|---:|
|md5_task|1 µs|100 µs|
|i2c_task|6 µs|100 µs|
|sdio_task|3 µs|1000 µs|
|igc_task|50 µs |1000 µs|
|ms5611_task|8 µs|1000 µs|
|bms_task|3 µs|1000 µs|
|datafusion_task|22 µs|100 ms|
|vario_task|15 µs|100 ms|
|system_task|5 µs|100 ms|
|sound_task|4 µs|100 ms|
|gui_task|12 ms|100 ms|
|gps_task|50 µs|100 ms|



# Measured Timing
### Timing of Task Groups:
![Measured_Timing_Task.png](img/Measured_Timing_Task.png)

### Timing with Buses:
![Measured_Timing_Bus.png](img/Measured_Timing_Bus.png)

# Task Specification
## *ms5611_task*
|Command|Called Commands| Self Sequences | Total Sequences|
|---|---|:---:|:---:|
|ms5611_init()|-|10|10|
|ms5611.idle()|ms5611_get_pressure()|2|9|
|ms5611_get_temperature()|-|3|3|
|ms5611_get_pressure()|ms5611_get_temperature()|4|7|