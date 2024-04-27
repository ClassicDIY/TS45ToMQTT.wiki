TS45ToMQTT/CC1/tele/LWT  
>Online / Offline  

TS45ToMQTT/CC1/stat/ctrl
>{
  > "equalize" : false,
  > "disconnect" : false
}

TS45ToMQTT/CC1/stat/info  
>{
  "manufacturer" : "Morningstar Corp.",
  "model" : "TS-45",
  "version" : "v01.04.08",
  "ChargeRegulatorReferenceVoltage" : 14,
  "DipSwitch" : "Off|Off|On|Off|Off|Off|Off|On",
  "ControlModeCode" : 0,
  "ControlMode" : "Charge"
}  

TS45ToMQTT/CC1/stat/readings  

>{  
  "BatteryVoltage" : 13.87,
  "BatterySenseVoltage" : 0,
  "ArrayLoadVoltage" : 14.37,
  "ChargeCurrent" : 0,
  "LoadCurrent" : 0,
  "BatteryVoltage_Slow" : 13.89,
  "HeatsinkTemperature" : 18,
  "BatteryTemperature" : 25,
  "AmpHoursResetable" : 0,
  "AmpHoursTotal" : 0,
  "HourMeter" : 25299,
  "AlarmCode" : 1,
  "Alarms" : "RTS open",
  "FaultCode" : 0,
  "Faults" : "None",
  "ControlStateCode" : 5,
  "ControlState" : "Bulk",
  "PWM" : 24 
}


## Sample MQTT command;  
>topic: TS45ToMQTT/CC1/cmnd  
>payload: {"equalize":1}  


## > Available commands;
* equalize (off:0, On:1)
* disconnect (off:0, On:1)
* clearAhTotal
* clearAhResetable
* resetServiceReminder
* clearFaults
* clearAlarms
* reboot
