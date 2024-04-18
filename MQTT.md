TS45ToMQTT/CC1/tele/LWT  
>Online / Offline  


TS45ToMQTT/CC1/stat/info  
>{
  "manufacturer" : "Morningstar Corp.",  
  "model" : "TS-45",  
  "version" : "v01.04.08",  
  "nominalBatteryVoltage" : 14  
}  

TS45ToMQTT/CC1/stat/readings  

>{  
  "BatteryVoltage" : 11.99,  
  "BatterySenseVoltage" : 0,  
  "ArrayLoadVoltage" : 11.94,  
  "ChargeCurrent" : 0,  
  "LoadCurrent" : 0,  
  "BatteryVoltage_Slow" : 11.99,  
  "HeatsinkTemperature" : 21,  
  "BatteryTemperature" : 25,  
  "ChargeRegulatorReferenceVoltage" : 14,  
  "AmpHoursResetable" : 0,  
  "AmpHoursTotal" : 0,  
  "HourMeter" : 25275,  
  "Alarm" : 1,  
  "Fault" : 0,  
  "DipSwitch" : 32,  
  "ControlMode" : 0,  
  "ControlState" : 5,  
  "PWM" : 100  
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
