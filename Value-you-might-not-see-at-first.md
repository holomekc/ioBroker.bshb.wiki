# Faults
```JSON
{ 
   "path":"/devices/hdm:ZigBee:xxx/services/BatteryLevel",
   "@type":"DeviceServiceData",
   "id":"BatteryLevel",
   "deviceId":"hdm:ZigBee:xxx",
   "faults":{ 
      "entries":[ 
         { 
            "type":"LOW_BATTERY",
            "category":"WARNING"
         }
      ]
   }
```
a faults state is created by adapter in every device and it is pointing to entries. So it is always a list. An empty list when no entry is available. I am not sure which device has which kind of error but here some values I could find:

* type
  * LOW_BATTERY
  * CRITICALLY_LOW_BATTERY
  * TAMPERED
* category
  * INFO
  * WARNING
  * ERROR