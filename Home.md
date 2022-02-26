
# Irrigation system (a Klic project)

The purpose of this project is to have a irrigation controller for a small to medium garden, it will have a 
humidity, motion, rain sensors these will be used to determine if the valve will be opened
Also the system should allow the possibility to program the time and day to open the valve and the duration

Table:Pin Assignment<pin-assignment>

| Device          | Pin              | Type                         |
| :-------------- | :--------------- | :--------------------------- |
| Button left     | D0               | Digital                      |
| Button right    | D5               | Digital                      |
| Button up       | D6               | Digital                      |
| Button down     | D7               | Digital                      |
| Button enter    | D8               | Digital                      |
| Rain Sensor     | D4               | Digital                      |
| Real Time Clock | D1,D2 (SCL, SDA) | I2C                          |
| Display         | D1,D2 (SCL, SDA) | I2C                          |
| PIR Sensor      | D3               | Digital                      |
| Relays          | D1,D2 (SCL, SDA) | I2C (managed by IO Expander) |
| Humidity Sensor | A0               | Analog                       |


## Components

the system will include different digital and analog sensors as well will drive signals to control devices
a display and navigation buttons will be connected to configure, review the status of the system

### Analog Sensors

It will have one analog sensor to measure humidity, it is connected as specified in the [table](#pin-assignment), the range that can read is between 0 and _TBD_ and will be mapped in a range from _TBD_ to _TBD_
this value will be saved to be used a a decision to turn out a water valve.

### Digital Sensors

there will be different sensors to control the system

#### Rain sensor

This sensor will be connected as shown in the table [table](#pin-assignment), the sensor need to be reviewed before turning on any valve, if the sensor indicates that it is raining, then the valve must not be turned on, and must ensure that is off.

#### PIR Sensor

This sensor detects the presence of movement, the main purpose in this project is to avoid turning on the irrigation valves when some one is in the area. the efficiency of this will depend of the correct location of the sensor. The software will verify if the sensor detects or not in order to make a decision.

#### Buttons

the system will have 5 push buttons connected to the pin as specified in the [table](#pin-assignment), these buttons will be used to navigate in the display to configure, verify status and turn on/off the system. it will have 5 buttons, "Right", "Left", "Up", "Down" and "Enter".

### Real Time Clock (RTC)

The purpose of this component is to be used as backup to maintain the current time and date, the system primary source of this information will be using a NTP (network Time Protocol) through Internet, the software should verify if there is not connection to the server, then will use the value in this RTC, if the connection to the server is successful, then will update the value in this RTC.

### Display

The display considered for this design will be an OLED display SS1306 with a resolution of 128x64 pixels. The options to be displayed will be designed considering this resolution.

### Relays

The system will handle 5 relays where 4 are used to control the irrigation valve and one is used to energize the AC source required for the valves.

## Framework

The development will be using the Arduino&copy; framework, this means that the main components of the program will be `setup()` and `loop()` 

## Operation

- The software should provide a way to turn off the system, this means that no valves will be enable when in off mode.
- Configuration: the system must have a configuration mode, while in this mode not other actions can be executed. The features supported will be:
  - Set up day of the week and time the valves will be open, this should be for each valve independently.
  - The time that the opened valve will remain in that state.
  - Select usage mode of the PIR sensor
    - **Activation mode** when is this mode, a valve need to be associated too. This feature will activate the assigned valve once a presence is detected. This mode is useful to drive off any undesirable pet/person.
    - **Deactivation mode** in this mode the functionality is the opposite, if presence is detected, then do **not** activate any valve.
  - When the system is not in configuration mode, it will display date, time and status of each valve.
- Turn on valve: turning on of the valves are mutually exclusive meaning that only **one** can be on at the time.
  - some conditions need to occurs to do it as described in the diagram. **NOTE:** In this flow the PIR must be in _Activation mode_.

```mermaid
stateDiagram-v2

  state TurnValveOnFlow {
    [*] --> IsRaining
    IsRaining --> DoNotTurnValve : yes
    IsRaining --> IsPIRActive : no
    IsPIRActive --> DoNotTurnValve: yes
    IsPIRActive --> HumidityHigh : no
    HumidityHigh --> IsAnyValveOn : no
    HumidityHigh --> DoNotTurnValve : yes
    IsAnyValveOn --> DoNotTurnValve: yes
    IsAnyValveOn --> TurnValveOn : no
    
  }
```
since it consider to maintain the AC power source for the valve in save mode, it means that should be disconnected, one relay is used to control it, therefore before turning a valve on, it is required to turn the AC source on before.

```mermaid
stateDiagram-v2
  state TurnValveOn {
    "Turn_On_AC_Relay" --> "Turn_On_Irrigation_Valve"
  }

  state TurnValveOff {
    Turn_Off_Irrigation_Valve --> Turn_Off_AC_Relay
  }
```

- RTC update, as mentioned before this module is been used as a backup source of date and time when no internet connection is detected or have no access to the NTP server,

```mermaid
stateDiagram-v2

  state ReadTime {
    [*] --> IsWifiOn
    IsWifiOn --> GetFromNTPServer : yes
    IsWifiOn --> GetFromRTC : no
    GetFromNTPServer --> UpdateRTC
    UpdateRTC --> UseTimeDate
    GetFromRTC --> UseTimeDate
    
  }
```
