This example will show how an integration of a Bosch Thermostat to Yahka can look like. The value used in this example may differ from yours. Also the name "Thermostat" in this example is maybe not the best one for your. Maybe something like: "Livingroom Thermostat" would be better for you. But this is an example so here we go...

Further information regarding Yahka can be found [here](https://github.com/jensweigele/ioBroker.yahka)

### How will the thermostat work?
* You will be able to set the current setpointTemperature which will be valid until your profile changes the value again
* Homekit heating: Start boost mode of thermostat
* Off: will set summer mode of thermostat

### Precondition:
* Create in 0_userdata.0 => Bosch.<ThermostatName>.CurrentHeatingCoolingState with type number
* Create in 0_userdata.0 => Bosch.<ThermostatName>.TargetHeatingCoolingState with type number

The additional states are necessary because the thermostat is a bit picky regarding boostmode and summermode. You need to disable one value before the other can be activated. Furthermore, we have two states which we need to combine

### Configuration in Yahka:
You need to change properties on the left side as well as InOut and some conversions.
![general-config](https://github.com/holomekc/ioBroker.bshb/blob/master/wiki/images/examples/yahka-thermostat/general-config.PNG)
![current-values](https://github.com/holomekc/ioBroker.bshb/blob/master/wiki/images/examples/yahka-thermostat/current-values.PNG)
![target-values](https://github.com/holomekc/ioBroker.bshb/blob/master/wiki/images/examples/yahka-thermostat/target-values.PNG)

So far so good. Now we need a logic which cannot be written in Yahka directly. At least I found no way to do that. I used [JavaScript Script Engine](https://github.com/ioBroker/ioBroker.javascript)

### Logic:
There I created a TypeScript script which you can see below. In my example the name of the thermostat is "Thermostat"

You can adjust the values in the script like debounce in case you want to prevent to quick changes via homekit ui. The logic starts in the three on functions at the bottom and the other functions are just to make the usage easier.

functions:
* debounce: helper function to prevent to fast changes. I copied the function from [here](https://davidwalsh.name/javascript-debounce-function) and to be honest I did not check how it works but it does so...
* setValue: Sets TargetHeatingCoolingState and CurrentHeatingCoolingState with a short delay so that homekit is behaving the correct way. Called by onValueChanged.
* onValueChanged: checks for boost and summer mode and decides which value to set via setValue function.
* onHomekitChanged: Changes boost and summer mode depending on what was triggered in homekit. In this function you will see the important stuff mentioned above. You cannot set a value to true directly. You need to set the otherone to false before.

```TypeScript
const debounce = (func, wait, immediate?) => {
	var timeout;
	return function() {
		var context = this, args = arguments;
		var later = function() {
			timeout = null;
			if (!immediate) func.apply(context, args);
		};
		var callNow = immediate && !timeout;
		clearTimeout(timeout);
		timeout = setTimeout(later, wait);
		if (callNow) func.apply(context, args);
	};
};

const setValue = (val) => {
    setState("0_userdata.0.Bosch.Thermostat.TargetHeatingCoolingState", val, true);

    setTimeout(() => {
        setState("0_userdata.0.Bosch.Thermostat.CurrentHeatingCoolingState", val, true);
    }, 1000);
};

const onValueChanged = () => {
    const boost = getState('bshb.0.roomClimateControl_hz_2.RoomClimateControl.boostMode').val;
    const summer = getState('bshb.0.roomClimateControl_hz_2.RoomClimateControl.summerMode').val;

    if(boost) {
        setValue(1);
    } else if(summer) {
        setValue(0);
    } else {
        setValue(3);
    }
};

const onHomekitChanged = () => {
    const state = getState('0_userdata.0.Bosch.Thermostat.TargetHeatingCoolingState').val;

    if(state === 1) {
        setState("bshb.0.roomClimateControl_hz_2.RoomClimateControl.summerMode", false);
        setTimeout(() => {
            setState("bshb.0.roomClimateControl_hz_2.RoomClimateControl.boostMode", true);
        }, 1000);
    } else if(state === 0) {
        setState("bshb.0.roomClimateControl_hz_2.RoomClimateControl.boostMode", false);
        setTimeout(() => {
            setState("bshb.0.roomClimateControl_hz_2.RoomClimateControl.summerMode", true);
        }, 1000);
    } else {
        setState("bshb.0.roomClimateControl_hz_2.RoomClimateControl.summerMode", false);
        setState("bshb.0.roomClimateControl_hz_2.RoomClimateControl.boostMode", false);
    }
};

on({id: "bshb.0.roomClimateControl_hz_2.RoomClimateControl.boostMode", change: "any"},
function(obj) {
    if(obj.state.ack){
        // confirmed state from controller
        debounce(onValueChanged, 500)();
    } else {
        // state changed by command
    }
});

on({id: "bshb.0.roomClimateControl_hz_2.RoomClimateControl.summerMode", change: "any"},
function(obj) {
    if(obj.state.ack){
        // confirmed state from controller
        debounce(onValueChanged, 500)();
    } else {
        // state changed by command
    }
});

on({id: "0_userdata.0.Bosch.Thermostat.TargetHeatingCoolingState", change: "any"},
function(obj) {
    if(obj.state.ack){
        // confirmed state from our logic
    } else {
        // state from homekit
        debounce(onHomekitChanged, 500)();
    }
});

```

PS: I would recommend to define some constant variables at the top of the script so that you do not need to repeat the same ids all the time.
