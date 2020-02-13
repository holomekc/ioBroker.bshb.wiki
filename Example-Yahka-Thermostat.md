This example will show how an integration of a Bosch Thermostat to Yahka can look like.

Further information regarding Yahka can be found [here](https://github.com/jensweigele/ioBroker.yahka)

How will the thermostat work. You will be able to set the current setpoinTemperature which will be valid until your profile changes the value again. Heating in Homekit will start boost mode of thermostat. Off will set summer mode of thermostat

Precondition:
* Create in 0_userdata.0 => Bosch.<ThermostatName>.CurrentHeatingCoolingState with type number
* Create in 0_userdata.0 => Bosch.<ThermostatName>.TargetHeatingCoolingState with type number

The additional states are necessary because the thermostat is a bit picky regarding boostmode and summermode. You need to disable one value before the other can be activated. Furthermore, we have two states which we need to combine

Configuration in Yahka:
![general-config](https://github.com/holomekc/ioBroker.bshb/blob/master/wiki/images/examples/yahka-thermostat/general-config.PNG)
![current-values](https://github.com/holomekc/ioBroker.bshb/blob/master/wiki/images/examples/yahka-thermostat/current-values.PNG)
![target-values](https://github.com/holomekc/ioBroker.bshb/blob/master/wiki/images/examples/yahka-thermostat/target-values.PNG)

So far so good. We now need a logic which cannot be written in Yahka. At least I found no way to do that directly. I used ![JavaScript Script Enginge](https://github.com/ioBroker/ioBroker.javascript)

