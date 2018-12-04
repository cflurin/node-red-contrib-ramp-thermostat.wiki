First let's see how a mechanical thermostat works, generally you can set the day/night temperature and the 
start/end time. 

![mechanicalthermostat](https://user-images.githubusercontent.com/5056710/49441963-5700f300-f7c8-11e8-97a6-866ce10ba42f.jpg)

The chart shows the target temperature for following settings:

```sh
day time: 07:00 until 19:00
day temp: 20 °C

night time: 19:00 until 07:00
day temp: 18 °C
```
![basiconoff](https://user-images.githubusercontent.com/5056710/49441599-4e5bed00-f7c7-11e8-8f6c-f37ccb48f4f0.png)

This means that at 07:00 the target (setpoint) is set to 20°C until 19:00 where the target is set to 18°C.

But the actual temperature is obviously not the same as the target, the actual temp will increase/decrease until the actual temp is equal to the target.

How long it takes, depends on your house construction and on the outdoor temperature. So the chart may look as follow:
 
![basiconofftemp](https://user-images.githubusercontent.com/5056710/49441604-50be4700-f7c7-11e8-9838-0a988be90d36.png)

How does the ramp-thermostat work?

It works like a programmable thermostat with an additional ramp (gradient) generally used when the heating is turned on. Let's take a look at two scenarios:

A) outdoor temperature = 5°C
B) outdoor temperature = 6°C

....