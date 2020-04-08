This will be a little bit more complex.
The first script will create a structure for states we will use in Yahka. Replace the variables accordingly:
* MOTION_GROUP
name of the group which will contain presence and lowBattery information of one motion sensor
* MOTION_GROUP_NAME
readable name in ioBroker for the group

You only need to execute the script once!

```JavaScript
const MOTION_GROUP = 'living_room_motion';
const MOTION_GROUP_NAME = 'Living room motion sensor';

setObject('0_userdata.0.yahka', {
    common: {
            name: 'Yahka'
    },
    native: {},
    type: 'group'
});

setObject('0_userdata.0.yahka.' + MOTION_GROUP, {
    common: {
            name: MOTION_GROUP_NAME
    },
    native: {},
    type: 'group'
});


setObject('0_userdata.0.yahka.' + MOTION_GROUP + '.presence', {
    common: {
            name: 'Presence',
            type: 'boolean',
            role: 'sensor.motion',
            read: true,
            write: false
    },
    native: {},
    type: 'state'
});

setState('0_userdata.0.yahka.' + MOTION_GROUP + '.presence', {val: false, ack: true});

setObject('0_userdata.0.yahka.' + MOTION_GROUP + '.lowBattery', {
    common: {
            name: 'Low Battery',
            type: 'boolean',
            role: 'indicator.lowbat',
            read: true,
            write: false
    },
    native: {},
    type: 'state'
});

setState('0_userdata.0.yahka.' + MOTION_GROUP + '.lowBattery', {val: false, ack: true});
```

Then we will see the structure:
```
0_userdata.0
  |- yahka
    |- living_room_motion
      |- lowBattery
      |- presence
```

After that we also need the logic to map the bosch values to the new states. Replace the variables at the top accordingly:
* BOSCH_MOTION
lastMotionDetected state of bosch motion sensor
* BOSCH_BATTERY_FAULT
faults state of BatteryLevel of a bosch motion sensor
* MOTION_GROUP
name of the group which contains presence and lowBattery information of one motion sensor
* DURATION
time when presence will be reset to false. Time is in ms.

This script needs to stay enabled because it basically maps the data from bosch in a format which is easier to understand for Yahka.

```JavaScript
const BOSCH_MOTION = 'bshb.0.hdm:ZigBee:0000000000000000.LatestMotion.latestMotionDetected';
const BOSCH_BATTERY_FAULT = 'bshb.0.hdm:ZigBee:0000000000000000.BatteryLevel.faults';
const MOTION_GROUP = 'living_room_motion';
const DURATION = 10000;

on({id: BOSCH_MOTION, change: "any"}, (obj) => {
    if(obj.state.ack){
        // confirmed state from controller
        setState('0_userdata.0.yahka.' + MOTION_GROUP + '.presence', {val: true, ack: true});

        setTimeout(() => {
            setState('0_userdata.0.yahka.' + MOTION_GROUP + '.presence', {val: false, ack: true});
        }, DURATION);
    } else {
        // state changed by command
    }
});

on({id: BOSCH_BATTERY_FAULT, change: "any"}, (obj) => {
    if(obj.state.ack){
        // confirmed state from controller
        const value = obj.state.val;
        let lowBat = false;
        if(value && Array.isArray(value)) {
            value.forEach(entry => {
                if(entry.type === 'LOW_BATTERY') {
                    lowBat = true;
                }
            });
        }
        
        setState('0_userdata.0.yahka.' + MOTION_GROUP + '.lowBattery', {val: lowBat, ack: true});
    } else {
        // state changed by command
    }
});

```

# Service-Typ:
MotionSensor

# MotionDetected
State: 0_userdata.0.yahka.<MOTION_GROUP>.presence

## Conversion:
passthrough

# StatusLowBattery
State: 0_userdata.0.yahka.<MOTION_GROUP>.lowBattery

## Conversion:
Script

To HomeKit
```JavaScript
return value ? 1 : 0;
```

To ioBroker
```JavaScript
```