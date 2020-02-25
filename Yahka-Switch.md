# Service-Typ:
Switch

# On
State: bshb.0.hdm:HomeMaticIP:xxx.PowerSwitch.switchState

# Conversion:
Script 
To Homekit:
```JavaScript
if(value === 'ON') {
    return true;
}else {
    return false;
}
```

To iobroker 
```JavaScript
if(value){
    return 'ON';
} else {
    return 'OFF';
}
```