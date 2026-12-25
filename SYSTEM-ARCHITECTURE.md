
# BMS SYSTEM ARCHITECTURE

## 1. Overview

The proposed Battery Management System uses an STM32 microcontroller to monitor a 3S lithium-ion battery pack.

## 2. System Components

1. Lithium-Ion Battery Pack (3S)
2. Voltage Measurement Circuit
3. Current Sensor
4. Temperature Sensor
5. STM32 Microcontroller
6. LCD Display
7. Buzzer Alarm
8. Battery Protection Circuit

## 3. System Block Diagram

```text
   3S LITHIUM BATTERY
           |
     +-----+------+
     |            |
 Voltage       Current
 Sensor        Sensor
     |            |
     +-----+------+
           |
    TEMPERATURE SENSOR
           |
           v
    STM32 MICROCONTROLLER
           |
     +-----+------+
     |      |     |
    LCD   BUZZER  |
                 |
          PROTECTION
            CIRCUIT
                 |
          LOAD / CHARGER
```

## 4. System Operation

The sensors collect battery operating information.

The STM32 processes the measurements and determines the system operating condition.

The LCD displays battery information, while the buzzer provides warnings during abnormal conditions.

The proposed protection circuit provides electrical disconnection when configured safety limits are exceeded.

## 5. Development Status

Current stage: Research and documentation.

Hardware and firmware implementation: Pending.

Experimental validation: Pending.

## 6. Future Development

- Individual cell voltage monitoring.
- Battery balancing.
- SOC estimation.
- SOH estimation.
- Temperature protection.
- Wireless monitoring.
- CAN communication.
