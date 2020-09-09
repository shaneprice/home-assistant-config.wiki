After my HD died on my NUC and I didn't have a proper backup I decided to try keep a github record of all the configuration changes I made to help in the future or someone else.


***


## Aeotec Sensor

All my sensors are powered by mains not batteries

| Configuration Parameter        | From           | To           |
| ------------- |:-------------:| -----:|
| 3: On time |240| 60 |
| 5: Command Options      |Basic Set| Binary Sensor Report |
| 111: Group 1 Interval | 3600 | 30 |
| 81: LED blinking report | Enable LED blinking | Completely disable LED for motion, wakeup, and sensor report |

