# Service-Typ: ContactSensor

# StatusLowBattery
State: bshb.0.hdm:HomeMaticIP:xxx.BatteryLevel.faults

Conversion: 
To Homekit: 
```JavaScript
for(let i = 0; i < value.length; i++) {
  if(value[i].type === "LOW_BATTERY" || value[i].type === "CRITICALLY_LOW_BATTERY") {
    return 1;
  }
}
return 0;
```

# ContactSensorState
State: bshb.0.hdm:HomeMaticIP:xxx.ShutterContact.value

Conversion:
To Homekit:
```JavaScript
if(value === "OPEN") {
  return 1;
} else {
  return 0;
}
```