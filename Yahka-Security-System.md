# How to integrate the Bosch SmartHome Security System into HomeKit using the ioBroker Plugins Node-Red and YaHKa

## Thank You!
Big thank you to [@MrDrache333](https://github.com/MrDrache333) for providing this guide.

## Requirements
- Installed Node-RED Adapter
- Installed YaHKa-Adapter
- Installed and configured bshb-Adapter

## Create objects in ioBroker
Please create the following datapoints in ioBroker

```
0_userdata.0
  |- Yahka_Devices
     |- SecuritySystem
        |- targetState (Numeric 0-3)
        |- currentState (Numeric 0-4)
```

## Import example into Node-Red
Import the following nodes into Node-Red and change the objects to your needs
```json
[
    {
        "id": "5a47e3bd.4bd22c",
        "type": "ioBroker in",
        "z": "a82bdceb.4f65d",
        "name": "Bosch Alarmanlage Status",
        "topic": "bshb.0.intrusionDetectionSystem.IntrusionDetectionControl.value",
        "payloadType": "value",
        "onlyack": "",
        "func": "all",
        "gap": "",
        "fireOnStart": "false",
        "x": 150,
        "y": 1020,
        "wires": [
            [
                "a76a6f68.f61a2"
            ]
        ]
    },
    {
        "id": "56b29dc0.6e63dc",
        "type": "ioBroker in",
        "z": "a82bdceb.4f65d",
        "name": "Bosch Alarmstatus",
        "topic": "bshb.0.intrusionDetectionSystem.SurveillanceAlarm.value",
        "payloadType": "value",
        "onlyack": "",
        "func": "all",
        "gap": "",
        "fireOnStart": "false",
        "x": 130,
        "y": 1080,
        "wires": [
            [
                "a76a6f68.f61a2"
            ]
        ]
    },
    {
        "id": "b8fa720e.76e278",
        "type": "ioBroker out",
        "z": "a82bdceb.4f65d",
        "name": "HomeKit Alarmanlage currentstate",
        "topic": "0_userdata.0.Yahka_Devices.SecuritySystem.currentState",
        "ack": "true",
        "autoCreate": "false",
        "stateName": "",
        "role": "",
        "payloadType": "",
        "readonly": "",
        "stateUnit": "",
        "stateMin": "",
        "stateMax": "",
        "x": 840,
        "y": 1020,
        "wires": []
    },
    {
        "id": "dfc422ad.2eec2",
        "type": "ioBroker in",
        "z": "a82bdceb.4f65d",
        "name": "HomeKit Alarmanlage Targetstate",
        "topic": "0_userdata.0.Yahka_Devices.SecuritySystem.targetState",
        "payloadType": "value",
        "onlyack": "",
        "func": "rbe",
        "gap": "",
        "fireOnStart": "false",
        "x": 170,
        "y": 1140,
        "wires": [
            [
                "190d0f1b.963e39",
                "e5d3820d.646438"
            ]
        ]
    },
    {
        "id": "8863ec95.6479a8",
        "type": "function",
        "z": "a82bdceb.4f65d",
        "name": "",
        "func": "var armed = msg.payload == \"SYSTEM_ARMED\"\nvar alarm = msg.payload == \"ALARM_ON\"\nvar profile = Number(msg.activeProfile)\nif (armed){\n    if (profile === 0){\n        msg.payload = 1\n    }else if (profile === 1){\n        msg.payload = 2\n    }\n}else {\n    msg.payload = 3\n}\nif (alarm){\n    msg.payload = 4\n}\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "x": 600,
        "y": 1020,
        "wires": [
            [
                "b8fa720e.76e278"
            ]
        ]
    },
    {
        "id": "190d0f1b.963e39",
        "type": "function",
        "z": "a82bdceb.4f65d",
        "name": "",
        "func": "var value = Number(msg.payload);\nif (value === 0 || value === 3){\n    msg.payload = \"SYSTEM_DISARMED\"\n}else if (value === 1 || value === 2){\n    msg.payload = \"SYSTEM_ARMED\"\n}\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "x": 600,
        "y": 1100,
        "wires": [
            [
                "97bd5ba7.f115c"
            ]
        ]
    },
    {
        "id": "97bd5ba7.f115c",
        "type": "ioBroker out",
        "z": "a82bdceb.4f65d",
        "name": "Bosch Alarmanlage Status",
        "topic": "bshb.0.intrusionDetectionSystem.IntrusionDetectionControl.value",
        "ack": "false",
        "autoCreate": "false",
        "stateName": "",
        "role": "",
        "payloadType": "",
        "readonly": "",
        "stateUnit": "",
        "stateMin": "",
        "stateMax": "",
        "x": 820,
        "y": 1100,
        "wires": []
    },
    {
        "id": "a76a6f68.f61a2",
        "type": "ioBroker get",
        "z": "a82bdceb.4f65d",
        "name": "Aktives Profil",
        "topic": "bshb.0.intrusionDetectionSystem.IntrusionDetectionControl.activeProfile",
        "attrname": "activeProfile",
        "payloadType": "value",
        "x": 370,
        "y": 1020,
        "wires": [
            [
                "8863ec95.6479a8",
                "3cd51038.d5dd5"
            ]
        ]
    },
    {
        "id": "e5d3820d.646438",
        "type": "function",
        "z": "a82bdceb.4f65d",
        "name": "",
        "func": "var value = Number(msg.payload);\nif (value == 1){\n    msg.payload = \"0\"\n}else if (value == 2){\n    msg.payload = \"1\"\n}else\n    return null\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "x": 600,
        "y": 1160,
        "wires": [
            [
                "dc22653b.2e325"
            ]
        ]
    },
    {
        "id": "dc22653b.2e325",
        "type": "ioBroker out",
        "z": "a82bdceb.4f65d",
        "name": "Bosch Alarmanlage Profil",
        "topic": "bshb.0.intrusionDetectionSystem.IntrusionDetectionControl.activeProfile",
        "ack": "true",
        "autoCreate": "false",
        "stateName": "",
        "role": "",
        "payloadType": "",
        "readonly": "",
        "stateUnit": "",
        "stateMin": "",
        "stateMax": "",
        "x": 810,
        "y": 1160,
        "wires": []
    }
]
```
Now it should look like this:
![Bildschirmfoto 2021-01-29 um 16 32 04](https://user-images.githubusercontent.com/22854641/106294594-a2e83f00-624f-11eb-945d-4483b45b3a14.jpg)

## Configure the Security System in YaHKa
Create a new device and add the Security System service with the following settings:

![Bildschirmfoto 2021-01-29 um 16 34 04](https://user-images.githubusercontent.com/22854641/106294893-096d5d00-6250-11eb-879d-da70e25c1a32.jpg)

## (If not already done) Add the YaHKa-Bridge in the Home-App to your HomeKit devices
For this, klick in the YaHKa-Adapter configuration on the ioBroker-HUB (as shown in the image above) and use the configured pin to add the bridge to HomeKit.

The created Security System should then be automatically added to HomeKit.

In the Home-App you should get a new device with an Alarm-Light-Icon like this.
![Bildschirmfoto 2021-01-29 um 16 42 28](https://user-images.githubusercontent.com/22854641/106295636-fc9d3900-6250-11eb-826b-037505caace5.jpg)

You can now control your Bosch SmartHome Security System via HomeKit.
Right now the following actions in HomeKit perform the following actions in the Bosch Security System

ZUHAUSE/HOME <-> SYSTEM_DISARMED
ABWESEND/AWAY -> SYSTEM_ARMED
NACHT/NIGHT <-> SYSTEM_ARMED (This adapter does not support the ability to change the ARM-MODE at this time #36 )
AUS/OFF <-> SYSTEM_DISARM

If the System was disarmed by the Bosch SmartHome System the HomeKit App will show the State AUS/OFF. Therefore automations created by the Home-App will work (TRIGGERED, ACTIVATED and DEACTIVATED). 
![Bildschirmfoto 2021-01-29 um 16 50 03](https://user-images.githubusercontent.com/22854641/106296506-0d01e380-6252-11eb-8aa6-94920d0f947b.jpg)