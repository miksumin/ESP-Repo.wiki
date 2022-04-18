### System topics
* ESP-XXXXXX/System/online // сетевой статус контроллера (retain)
* ESP-XXXXXX/System/uptime // время работы контроллера в секундах
* ESP-XXXXXX/System/wanip // IP адрес подключения к WiFi сети

### Opentherm topics requied
* ESP-XXXXXX/Opentherm/Status // статус связи и статус котла (OnLine/OffLine/Fault)
* ESP-XXXXXX/Opentherm/CHstatus // статус контура CH котла (ON/OFF)
* ESP-XXXXXX/Opentherm/DHWstatus // статус контура DHW котла (ON/OFF)
* ESP-XXXXXX/Opentherm/TBoiler // температура подачи CH котла (fXX.X)°C
* ESP-XXXXXX/Opentherm/TWater // температура подачи DHW котла (fXX.X)°C
* ESP-XXXXXX/Opentherm/Flame // статус горелки котла (ON/OFF)
* ESP-XXXXXX/Opentherm/ModLevel // уровень модуляции горелки котла (nXX)%
* ESP-XXXXXX/Opentherm/CHmode // текущий режим CH котла (ON/OFF)
* ESP-XXXXXX/Opentherm/DHWmode // текущий режим DHW котла (ON/OFF)
* ESP-XXXXXX/Opentherm/CHTSet // текущая установка температуры CH котла (nXX)°C
* ESP-XXXXXX/Opentherm/DHWTSet // текущая установка температуры DHW котла (nXX)°C

### Opentherm order topics
* ESP-XXXXXX/Opentherm/SetCHmode // установка режима CH котла (0/1)
* ESP-XXXXXX/Opentherm/SetDHWmode // установка режима DHW котла (0/1)
* ESP-XXXXXX/Opentherm/SetCHtemp // установка температуры CH котла (nXX)°C
* ESP-XXXXXX/Opentherm/SetDHWtemp // установка температуры DHW котла (nXX)°C

### Opentherm topics depends on Boiler model
* ESP-XXXXXX/Opentherm/DHWFlowRate // скорость потока воды в DHW контуре котла (l/m)
* ESP-XXXXXX/Opentherm/FanSpeed // скорость вентилятора (rpm)
* ESP-XXXXXX/Opentherm/TempRet // температура обратки отопления (fXX.X)°C

### BLE sensor topics
* ESP-XXXXXX/Sensors/NAME/Temp // температура комнатного BLE датчика (fXX.X)°C
* ESP-XXXXXX/Sensors/NAME/Humi // влажность комнатного BLE датчика (nXX)%
* ESP-XXXXXX/Sensors/NAME/Bat // заряд батареи комнатного BLE датчика (nXX)%
* ESP-XXXXXX/Sensors/NAME/RSSI // Уровень сигнала BLE датчика
* ESP-XXXXXX/Sensors/NAME/Status // Статус BLE датчика

### Thermostat topics
* ESP-XXXXXX/Thermostat/Mode // режим работы термостата (1/0)
* ESP-XXXXXX/Thermostat/Status // статус термостата (ON/OFF)
* ESP-XXXXXX/Thermostat/TSet // текущая установка температуры термостата (fXX.X)°C

For multi-channel thermostat:
* ESP-XXXXXX/Thermos/ThermoName/Mode // режим работы термостата (1/0)
* ESP-XXXXXX/Thermos/ThermoName/Status // статус термостата (ON/OFF)
* ESP-XXXXXX/Thermos/ThermoName/TSet // текущая установка температуры термостата (fXX.X)°C

### Thermostat order topics
* ESP-XXXXXX/Thermostat/SetMode // установка режима работы термостата (0/1)
* ESP-XXXXXX/Thermostat/SetTemp // установка температуры термостата (fXX.X)°C

For multi-channel thermostat:
* ESP-XXXXXX/Thermos/ThermoName/SetMode // установка режима работы термостата (0/1)
* ESP-XXXXXX/Thermos/ThermoName/SetTemp // установка температуры термостата (fXX.X)°C