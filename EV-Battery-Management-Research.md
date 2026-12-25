
# EV Battery Management System with Charge Monitoring and Fire Protection

**Department:** Electronics and Communication Engineering  
**Institution:** Deccan College of Engineering and Technology, Hyderabad, Telangana, India  
**Project Type:** Final-Year BE ECE Research Project

## Abstract

Electric vehicles (EVs) depend on rechargeable battery packs for their performance and safety. Lithium-ion batteries provide high energy density but can be damaged by overcharging, excessive current, cell imbalance and abnormal temperature.

This project proposes a low-cost Battery Management System (BMS) using an STM32 microcontroller for a 3-series (3S) lithium-ion battery pack.

The proposed system monitors battery voltage, charging and discharging current, and temperature. The STM32 processes sensor information and displays operating conditions through an LCD. A buzzer provides alerts when abnormal conditions are detected, while a switching circuit is proposed to disconnect the charger or load during configured fault conditions.

The research focuses on battery monitoring, charge control, fault detection and electrical protection. Hardware implementation and experimental validation remain future work.

**Keywords:** Electric Vehicles, Battery Management System, STM32, Lithium-Ion Battery, Charge Monitoring, Thermal Protection, Automatic Cutoff.

## 1. Introduction

Electric vehicles are becoming increasingly important because of their energy efficiency and potential to reduce dependence on conventional fuels.

Lithium-ion batteries are widely used in EVs because of their high energy density and rechargeable characteristics.

However, batteries require proper monitoring and protection.

Common battery-related problems include:

- Overcharging
- Over-discharging
- Excessive charging current
- Excessive temperature
- Cell voltage imbalance
- Short circuits
- Thermal runaway risks

A Battery Management System monitors battery conditions and helps maintain safe operating limits.

## 2. Problem Statement

Basic battery monitoring systems may not provide sufficient information about voltage, current and temperature simultaneously.

This research proposes an integrated monitoring framework that can identify abnormal operating conditions, alert the user and initiate protective electrical cutoff.

## 3. Project Objectives

1. Monitor battery pack voltage.
2. Measure charging and discharging current.
3. Monitor battery temperature.
4. Display battery information through an LCD.
5. Generate buzzer alerts during abnormal conditions.
6. Propose automatic charging or load cutoff.
7. Develop a methodology for future functional testing.

## 4. Proposed System Architecture

The proposed system consists of the following functional blocks:

1. 3S Lithium-Ion Battery Pack
2. Voltage Measurement Circuit
3. Current Sensor
4. Temperature Sensor
5. STM32 Microcontroller
6. LCD Display
7. Buzzer Alarm
8. Switching and Protection Circuit

### Working Principle

The sensors measure battery operating parameters and provide signals to the STM32 controller.

The controller processes these signals and compares them with configured safety limits.

When an abnormal condition is detected, the system is intended to:

- Display a warning message.
- Activate the buzzer.
- Command the switching circuit to disconnect the relevant electrical path.

## 5. Battery Configuration

The proposed research uses a 3S lithium-ion battery configuration.

For conventional lithium-ion cells rated at 3.7 V nominal and 4.2 V maximum:

| Parameter | Illustrative value |
|---|---:|
| Series configuration | 3S |
| Nominal cell voltage | 3.7 V |
| Nominal pack voltage | 11.1 V |
| Maximum pack voltage | 12.6 V |

These values must be confirmed against the actual battery manufacturer's specifications.

Individual cell monitoring is important because total pack voltage alone cannot identify every cell imbalance.

## 6. Hardware Components

### STM32 Microcontroller
Acts as the central controller and processes sensor measurements.

### Voltage Sensor
Measures battery voltage through an appropriately designed and protected measurement circuit.

### Current Sensor
Measures charging and discharging current using a suitable Hall-effect sensor or shunt-based circuit.

### Temperature Sensor
Monitors battery temperature using an NTC thermistor or suitable digital sensor.

### LCD Display
Displays voltage, current, temperature and system status.

### Buzzer
Provides audible warnings when configured fault conditions occur.

### Switching Circuit
Provides a controlled means of disconnecting the charging or load path.

## 7. Mathematical Design

### Voltage Measurement

For a resistor divider:

VADC = VBAT × R2 / (R1 + R2)

Where:

- VBAT = Battery voltage
- R1 = Upper resistor
- R2 = Lower resistor
- VADC = ADC input voltage

### Current Measurement

For a shunt resistor:

VSHUNT = I × RSHUNT

Therefore:

I = VSHUNT / RSHUNT

### Temperature Measurement

An NTC thermistor can be used to estimate battery temperature from its resistance variation.

The sensor must be calibrated before practical measurements are considered reliable.

## 8. Proposed Software Methodology

The STM32 firmware is intended to perform the following operations:

1. Initialize ADC, LCD and GPIO.
2. Read voltage, current and temperature.
3. Convert sensor readings into engineering units.
4. Check sensor validity.
5. Compare readings with configured limits.
6. Display the operating status.
7. Activate the buzzer when a fault is detected.
8. Command the switching circuit when protection is required.

### Proposed Operating States

- NORMAL
- CHARGING
- WARNING
- FAULT
- RESET / RECOVERY

## 9. Proposed Experimental Evaluation

The future prototype should be evaluated using a safe, current-limited laboratory setup.

| Test | Expected response |
|---|---|
| Normal operation | Display normal readings |
| High voltage | Charging cutoff command |
| Low cell voltage | Fault indication |
| Excessive current | Overcurrent alert |
| High temperature | Temperature warning |
| Sensor failure | Sensor fault indication |
| Charge completion | Charging stop indication |

No experimental results are claimed at this research stage.

Dangerous overcharging, short-circuit and thermal-runaway tests must not be performed on an unprotected lithium-ion battery pack.

## 10. Limitations

The proposed design has several limitations:

- Hardware implementation is pending.
- Sensor calibration is yet to be completed.
- Experimental performance has not been measured.
- One temperature sensor may not detect every local hot spot.
- Pack voltage alone cannot identify individual cell imbalance.
- Electrical cutoff and buzzer warnings cannot extinguish a battery fire.

The proposed design is an educational research framework, not a certified automotive BMS.

## 11. Future Scope

Future development may include:

- Hardware implementation using STM32.
- Individual cell voltage monitoring.
- Passive cell balancing.
- State of Charge (SOC) estimation.
- State of Health (SOH) estimation.
- Multiple temperature sensors.
- CAN communication.
- Wireless battery monitoring.
- Data logging.
- Advanced thermal management.
- Comprehensive safety testing.

## 12. Conclusion

This research presents a proposed STM32-based Battery Management System for electric vehicle battery monitoring and protection.

The design focuses on voltage, current and temperature monitoring, LCD indication, buzzer alerts and protective electrical cutoff.

The proposed framework provides a foundation for future hardware implementation and experimental evaluation.

## 13. References

1. IEC 62619:2022, Safety requirements for secondary lithium cells and batteries.
2. R. Srinivasan et al., "Review—Thermal Safety Management in Li-Ion Batteries: Current Issues and Perspectives," Journal of The Electrochemical Society, 2020.
3. B. G. Carkhuff et al., "Impedance-Based Battery Management System for Safety Monitoring of Lithium-Ion Batteries," IEEE Transactions on Industrial Electronics, 2018.
4. Z. Liao et al., "A survey of methods for monitoring and detecting thermal runaway of lithium-ion batteries," Journal of Power Sources, 2019.
5. STMicroelectronics, STM32F3 Series Reference Manual.
6. S. Chavan et al., "Thermal runaway and mitigation strategies for electric vehicle lithium-ion batteries using battery cooling approach," Journal of Energy Storage, 2023.

*References should be checked against the original publications before formal submission.*
