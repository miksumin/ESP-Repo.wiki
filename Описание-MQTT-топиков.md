### System topics
* ESP-XXXXXX/System/online // сетевой статус контроллера (retain)
* ESP-XXXXXX/System/uptime // время работы контроллера в секундах
* ESP-XXXXXX/System/wanip // IP адрес подключения к WiFi сети

### Opentherm topics requied
* ESP-XXXXXX/Opentherm/OTStatus // статус связи и статус котла (OnLine/OffLine/Fault)
* ESP-XXXXXX/Opentherm/CHstatus // фактический статус контура CH котла (ON/OFF)
* ESP-XXXXXX/Opentherm/DHWstatus // фактический статус контура DHW котла (ON/OFF)
* ESP-XXXXXX/Opentherm/TBoiler // температура подачи CH котла (fXX.X)°C
* ESP-XXXXXX/Opentherm/TWater // температура подачи DHW котла (fXX.X)°C
* ESP-XXXXXX/Opentherm/Flame // статус горелки котла (ON/OFF)
* ESP-XXXXXX/Opentherm/ModLevel // уровень модуляции горелки котла (nXX)%
* ESP-XXXXXX/Opentherm/CHmode // текущий заданный режим CH котла (ON/OFF)
* ESP-XXXXXX/Opentherm/DHWmode // текущий заданный режим DHW котла (ON/OFF)
* ESP-XXXXXX/Opentherm/CHTSet // текущая установка температуры CH котла (nXX)°C
* ESP-XXXXXX/Opentherm/DHWTSet // текущая установка температуры DHW котла (nXX)°C
* ESP-XXXXXX/Opentherm/OTenable // текущее состояние управления котлом по шине Opentherm (ON/OFF)

Добавлена публикация данных Opentherm в формате JSON в топиках /Opentherm/status, /Opentherm/sensors, /Opentherm/settings

### Opentherm order topics
* ESP-XXXXXX/Opentherm/SetCHmode // установка режима CH котла ВКЛ/ВЫКЛ (0/1)
* ESP-XXXXXX/Opentherm/SetDHWmode // установка режима DHW котла ВКЛ/ВЫКЛ (0/1)
* ESP-XXXXXX/Opentherm/SetCHtemp // установка температуры CH котла (nXX)°C
* ESP-XXXXXX/Opentherm/SetDHWtemp // установка температуры DHW котла (nXX)°C
* ESP-XXXXXX/Opentherm/SetOTenable // включение/выключение управления котлом по шине Opentherm (0/1)

Внимание: При выключении режима CH котла прошивка выключает режим Термостата.

### Opentherm topics depends on Boiler model
* ESP-XXXXXX/Opentherm/DHWFlowRate // скорость потока воды в DHW контуре котла (l/m)
* ESP-XXXXXX/Opentherm/FanSpeed // скорость вращения вентилятора (rpm)
* ESP-XXXXXX/Opentherm/TempRet // температура обратной линии системы отопления (fXX.X)°C
* ESP-XXXXXX/Opentherm/CHPress // давление теплоносителя в контуре отопления (fXX.X)Атм

### BLE sensor topics
* ESP-XXXXXX/Sensors/NAME/Temp // температура BLE датчика (fXX.X)°C
* ESP-XXXXXX/Sensors/NAME/Humi // влажность BLE датчика (nXX)%
* ESP-XXXXXX/Sensors/NAME/Bat // заряд батареи BLE датчика (nXX)%
* ESP-XXXXXX/Sensors/NAME/RSSI // Уровень сигнала BLE датчика
* ESP-XXXXXX/Sensors/NAME/Status // Статус BLE датчика

Примечание: Начиная с версии 2.1 данные с датчика публикуются в JSON-формате в топике "ESP-XXXXXX/Sensors/NAME"

### Controls topics
* ESP-XXXXXX/Controls/NAME/State // Состояние контрола (0/1)
* ESP-XXXXXX/Controls/NAME/Status // Статус контрола (ON/OFF)

Примечание: Начиная с версии 2.1 данные контрола публикуются в JSON-формате в топике "ESP-XXXXXX/Controls/NAME"

### Controls order topics
* ESP-XXXXXX/Controls/NAME/SetValue // Установка состояние контрола (0/1)

### Thermostat topics
* ESP-XXXXXX/Thermostat/Mode // режим работы термостата (1/0)
* ESP-XXXXXX/Thermostat/Status // статус термостата (ON/OFF)
* ESP-XXXXXX/Thermostat/Target // текущая установка температуры термостата (fXX.X)°C

For multi-channel thermostat:
* ESP-XXXXXX/Thermos/Name/Mode // режим работы термостата (1/0)
* ESP-XXXXXX/Thermos/Name/Status // статус термостата (ON/OFF)
* ESP-XXXXXX/Thermos/Name/Target // текущая установка температуры термостата (fXX.X)°C

### Thermostat order topics
* ESP-XXXXXX/Thermostat/SetMode // установка режима работы термостата ВКЛ/ВЫКЛ (0/1)
* ESP-XXXXXX/Thermostat/SetTarget // установка температуры термостата (fXX.X)°C

Внимание: При выключении режима Термостата прошивка выключает режим CH котла.

For multi-channel thermostat:
* ESP-XXXXXX/Thermos/Name/SetMode // установка режима работы термостата (0/1)
* ESP-XXXXXX/Thermos/Name/SetTarget // установка температуры термостата (fXX.X)°C