FlightCount
Horus Widget that count number of flights

* flight considered successful: ofter 20sec the engine above 25%, and telemetry is active (to indicated that the model connected), and safe switch ON
* flight considered ended: ofter 20sec of battery disconnection (detected by no telemetry)
* _**warning: do NOT use this widget if model is using GV9!!!**_


widget assume as follow:
* the model have motor
* the motor is activated on chanel 3 (can be change in settings)
* there is telemetry with one of the above [RSSI|RxBt|A1|A2|1RSS|2RSS|RQly]
* there is a safe switch (arm switch)
*  global variable GV9 is free (i.e. not used)

states:
* ground --> flight-starting --> flight-on --> flight-ending --> ground
* all-flags on for 20s => flight-on
* no telemetry for 30s => flight-completed



![FlightCount1](https://user-images.githubusercontent.com/7026911/178123337-8a018baf-59f0-49c9-889a-d75c43bf715f.jpg)
