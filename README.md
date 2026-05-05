# AC-Voltage-Measurement-System-250V-RMS-
This project presents a safe, compact, and accurate AC voltage measurement system capable of measuring up to 250V RMS using a PIC microcontroller, ZMPT101B voltage sensor, a custom-designed PCB, and an LCD display for real-time monitoring.

# Overview

Direct measurement of high AC voltage is unsafe for microcontrollers due to their low voltage tolerance. This system uses an isolated sensing approach with the ZMPT101B module, combined with embedded processing and a dedicated PCB, to ensure accuracy, safety, and reliability in voltage measurement.

# Hardware Components
- Microcontroller: PIC
- Voltage Sensor: ZMPT101B (isolated AC voltage sensing)
- Display: 16×2 LCD
- Custom PCB: Designed for compact integration
  
# How It Works
- The ZMPT101B sensor scales down and isolates the AC input voltage.
- The analog signal is fed into the PIC microcontroller’s ADC.
- The microcontroller samples the waveform and computes the RMS voltage.
- The measured value is displayed on the LCD in real time.
