
# COMPLETE TECHNICAL DOCUMENTATION
## EV BATTERY MANAGEMENT SYSTEM

**Project Domain:** Electric Vehicle Technology  
**Department:** Electronics and Communication Engineering  
**Controller:** STM32  
**Battery Configuration:** 3S Lithium-Ion

---

# 1. SYSTEM ARCHITECTURE

The proposed BMS consists of a battery pack, voltage measurement circuit, current sensor, temperature sensor, STM32 microcontroller, LCD, buzzer and protection circuit.

The STM32 acts as the central processing unit and receives information from the connected sensors.

The processed information is used for battery monitoring and fault detection.

# 2. COMPONENT SELECTION

## 2.1 STM32 Microcontroller
Purpose:
- Sensor data acquisition.
- Battery parameter processing.
- LCD communication.
- Fault detection.
- Protection control.

## 2.2 Lithium-Ion Battery
Proposed configuration: 3S.

Nominal voltage: 11.1 V.
Maximum charging voltage: 12.6 V.

## 2.3 Voltage Measurement
A resistor divider and suitable input protection are proposed for measuring battery voltage.

## 2.4 Current Sensor
A Hall-effect or shunt-based current sensing arrangement can measure charging and discharging current.

## 2.5 Temperature Sensor
An NTC thermistor can monitor battery temperature.

## 2.6 LCD Display
Displays voltage, current, temperature and system status.

## 2.7 Buzzer
Provides audible warnings during abnormal operating conditions.

## 2.8 Protection Circuit
A suitable battery protection circuit and switching arrangement are required to disconnect the charging or load path during fault conditions.

# 3. CIRCUIT DESIGN REQUIREMENTS

The proposed electrical design contains the following sections:

1. Battery input and protection.
2. Voltage sensing interface.
3. Current sensing interface.
4. Temperature sensing interface.
5. STM32 controller interface.
6. LCD interface.
7. Buzzer driver.
8. Protection switching circuit.

All sensor outputs must remain within the electrical limits of the STM32.

The final circuit must include appropriate fuses, isolation where necessary, reverse-polarity protection and correctly rated switching components.

# 4. BATTERY MONITORING METHODOLOGY

The monitoring process consists of:

1. Read battery voltage.
2. Read charging or discharging current.
3. Read battery temperature.
4. Validate sensor measurements.
5. Process sensor data.
6. Compare measurements with battery manufacturer limits.
7. Display measurements.
8. Identify abnormal operating conditions.
9. Generate alerts.
10. Initiate the appropriate protection response.

# 5. PROPOSED SOFTWARE ALGORITHM

START

Initialize STM32.

Initialize ADC.

Initialize LCD.

Initialize sensor interfaces.

Initialize buzzer and protection outputs.

WHILE SYSTEM IS ACTIVE:

    Read battery voltage.

    Read battery current.

    Read battery temperature.

    Validate sensor readings.

    IF sensor readings are invalid:
        Display SENSOR FAULT.
        Disable unsafe operation.
        Activate warning.

    ELSE:
        Display battery parameters.

        Check voltage limits.

        Check current limits.

        Check temperature limits.

        IF abnormal condition is detected:
            Display WARNING.
            Activate buzzer.
            Command appropriate protection.

        ELSE:
            Display NORMAL STATUS.

END WHILE

STOP

Note: This is proposed algorithm pseudocode, not tested STM32 firmware.

# 6. BATTERY PROTECTION MECHANISMS

## 6.1 Overvoltage Protection
Prevents charging beyond the permitted cell voltage.

## 6.2 Undervoltage Protection
Protects cells from excessive discharge.

## 6.3 Overcurrent Protection
Identifies current exceeding the configured limits.

## 6.4 Temperature Protection
Identifies abnormal battery temperature.

## 6.5 Cell Balancing
Maintains appropriate voltage balance between series-connected cells.

# 7. STATE OF CHARGE (SOC)

State of Charge represents the remaining available battery capacity as a percentage.

SOC (%) = Remaining Capacity / Rated Capacity × 100

Possible estimation methods:
- Coulomb counting.
- Open-circuit voltage estimation.
- Model-based estimation.

# 8. STATE OF HEALTH (SOH)

State of Health represents the condition of a battery compared with its original condition.

SOH (%) = Available Capacity / Original Rated Capacity × 100

SOH estimation can help evaluate battery ageing and degradation.

# 9. TESTING AND VALIDATION PLAN

The following tests are proposed for future implementation.

| Test | Expected outcome |
|---|---|
| Voltage monitoring | Accurate voltage display |
| Current monitoring | Current measurement |
| Temperature monitoring | Temperature indication |
| Overvoltage | Charging protection |
| Undervoltage | Discharge protection |
| Overcurrent | Fault indication |
| Sensor failure | Error indication |
| LCD operation | Correct parameter display |
| Buzzer operation | Audible warning |

No experimental results are claimed.

# 10. SAFETY CONSIDERATIONS

Lithium-ion batteries require appropriate protection during development and testing.

The design should include:
- Cell-level voltage monitoring.
- Suitable battery protection circuitry.
- Current limiting.
- Temperature monitoring.
- Correctly rated wiring.
- Proper fusing.
- Safe charging equipment.

Do not intentionally overcharge, short-circuit or heat an unprotected lithium-ion battery to test protection functions.

# 11. FUTURE DEVELOPMENT

The following developments are planned:

1. STM32 hardware implementation.
2. Individual cell monitoring.
3. Automatic cell balancing.
4. SOC estimation.
5. SOH estimation.
6. Wireless battery monitoring.
7. CAN communication.
8. Battery data logging.
9. Improved thermal management.
10. Experimental performance validation.

# 12. CURRENT DEVELOPMENT STATUS

Research and technical documentation: Completed.

System architecture research: Documented.

Component selection: Proposed.

Circuit implementation: Pending.

STM32 firmware implementation: Pending.

Hardware prototype: Pending.

Experimental validation: Pending.

# 13. CONCLUSION

This research proposes an STM32-based Battery Management System for electric vehicle applications.

The system focuses on voltage, current and temperature monitoring, fault detection, audible alerts and protective electrical cutoff.

The proposed architecture provides a foundation for future hardware implementation and software development.

# 14. REFERENCES AND TECHNICAL RESOURCES

1. IEC 62619:2022 – Safety requirements for secondary lithium cells and batteries.
2. STMicroelectronics – STM32 Microcontroller Documentation.
3. Gregory L. Plett – Battery Management Systems, Volume I.
4. Gregory L. Plett – Battery Management Systems, Volume II.
5. IEEE publications on lithium-ion battery monitoring and battery management.

All external technical references should be checked against their original publications before formal academic submission.

---

**PROJECT STATUS: RESEARCH AND DOCUMENTATION**

This document describes a proposed engineering design. It does not claim completed hardware, firmware or experimental results.
