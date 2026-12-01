<h1 align="center">Vaccine Storage Monitoring and Control System</h1>

This embedded system is designed to help preserve the integrity of immunobiological supplies (vaccines) inside a simulated storage chamber. The system uses an MSP430F5529 microcontroller to acquire temperature, relative humidity, and light measurements, control ventilation based on temperature, and provide local visual and audible alerts.

<p align="center">
  <img src="imagens/bancada1.jpg" alt="Assembled bench setup" width="30%">
  <img src="imagens/bancada2.jpg" alt="MSP430 LaunchPad and LCD" width="30%">
  <img src="imagens/bancada3.jpg" alt="Chamber interior with fan and DHT11" width="30%">
</p>

<p align="center">
  <em>A detailed project report (in Portuguese) is available in <a href="relatorio.pdf"><code>relatorio.pdf</code></a>.</em>
</p>

## Overview

The firmware coordinates sensor acquisition, actuator control, alarms, and a local LCD interface. It is organized around a periodic superloop, with hardware timers and interrupts supporting PWM generation, button handling, and audible alerts.

### Main features

- Temperature acquisition with the LM35 analog sensor and a 64-sample moving average.
- Relative humidity measurement using the DHT11 digital sensor.
- Relative light-level measurement using an LDR and a voltage divider.
- Four-state ventilation control with hysteresis and proportional PWM in the heating range.
- Independent LED indicators for temperature, humidity, and light-level violations.
- Audible alarm with a five-second confirmation interval for persistent temperature or light-level violations.
- 16×2 LCD interface with button-based navigation between measurement screens.

## Hardware

<table>
  <tr>
    <td align="center">
      <img src="imagens/vaccineHardware.png" alt="System block diagram" width="650">
      <br>
      <em>Block diagram (labels in Portuguese)</em>
    </td>
  </tr>
</table>

| Component | Purpose |
|---|---|
| MSP430F5529 LaunchPad | Main microcontroller |
| LM35 | Analog temperature measurement |
| DHT11 | Relative humidity measurement |
| LDR and 10 kΩ resistor | Relative light-level measurement |
| 12 V DC fan | Chamber ventilation |
| L298N H-bridge module | Fan driver |
| 16×2 LCD with I²C backpack | Local display |
| Push button | LCD screen navigation |
| Active 5 V buzzer | Audible warning |
| Three LEDs | Temperature, humidity, and light-level indicators |
| External 12 V supply | Fan power |

### Pin mapping

| Function | MSP430 pin | Peripheral / interface |
|---|---|---|
| LDR | P6.0 | ADC12 channel A0 |
| LM35 | P6.1 | ADC12 channel A1 |
| DHT11 | P6.3 | GPIO, single-wire signaling |
| Fan control | P1.4 | Timer_A0, TA0.3 (PWM) |
| LCD SDA | P3.0 | I²C |
| LCD SCL | P3.1 | I²C |
| Navigation button | P2.6 | GPIO interrupt |
| Buzzer | P2.4 | GPIO |
| Temperature LED | P2.0 | GPIO |
| Light-level LED | P2.2 | GPIO |
| Humidity LED | P2.3 | GPIO |

The fan is powered from the external 12 V supply and controlled through the L298N driver. The microcontroller and driver circuitry require a common ground.

## Firmware architecture

The source code is divided into three main areas:

```text
codigo/
├── app/
│   ├── interface.c
│   ├── interface.h
│   ├── leds.c
│   └── leds.h
├── src/
│   ├── adc.c / adc.h
│   ├── button.c / button.h
│   ├── buzzer.c / buzzer.h
│   ├── dht11.c / dht11.h
│   ├── lcd.c / lcd.h
│   └── pwm.c / pwm.h
├── utils/
│   ├── utils.c
│   └── utils.h
└── main.c
```

- **`main.c`** initializes the peripherals and coordinates the periodic superloop.
- **`src/`** contains low-level drivers for ADC, DHT11, PWM, LCD/I²C, button input, and buzzer control.
- **`app/`** implements application-level display management and LED alarm logic.
- **`utils/`** contains shared utilities and timing support.

### Main loop

The main loop runs with a nominal 50 ms delay between iterations. Temperature is sampled and filtered on every iteration; the LDR and DHT11 are read every 20 iterations, which is approximately once per second. The DHT11 read runs with interrupts disabled because of the timing-sensitive single-wire protocol.

During the first five seconds after startup, the fan stays off and the temperature LED and temperature buzzer logic are disabled, so the moving average can settle. The light and humidity alarms remain active during this period.

### Temperature filtering

The LM35 (10 mV/°C) is read through the MSP430's 12-bit ADC with a 3.3 V reference. A circular buffer stores 64 samples, and the firmware maintains a running sum to calculate the moving average efficiently. With one sample per loop iteration, the averaging window spans roughly three seconds. The filtered value is represented in tenths of a degree Celsius (for example, `253` represents `25.3 °C`).

### Ventilation control

The fan controller uses four states and hysteresis to avoid rapid switching around thresholds.

| State | Temperature condition | Fan duty cycle |
|---|---|---|
| Cold | Below 13.5 °C; returns to Normal at 14.0 °C | 0% |
| Normal | 13.5 °C to 18.0 °C | 20% |
| Heating | Above 18.0 °C up to 23.0 °C; returns to Normal at 17.5 °C | Linear ramp from 20% at 18.0 °C to 100% at 23.0 °C |
| Critical | At or above 23.0 °C; returns to Heating at 22.0 °C | 100% |

When the temperature falls back to 22.0 °C and the controller leaves the Critical state, the duty cycle steps down to the value on the Heating ramp (about 84%) instead of dropping straight to 20%.

PWM is generated by Timer_A0 on P1.4 (TA0.3), with a configured frequency of 10 kHz.

### Alarms and display

Three LEDs indicate out-of-range temperature, humidity, and light-level conditions. Hysteresis is applied to every threshold:

| Condition | Alarm activation | Alarm clear condition | LED | Buzzer |
|---|---:|---:|:---:|:---:|
| Temperature low | Below 13.5 °C | At or above 14.0 °C | Yes | Yes |
| Temperature high | Above 18.0 °C | At or below 17.5 °C | Yes | No |
| Temperature critical | At or above 23.0 °C | Below 22.0 °C | Yes | Yes |
| Humidity low | Below 50% RH | At or above 55% RH | Yes | No |
| Humidity high | Above 75% RH | At or below 70% RH | Yes | No |
| Light level | At or above 35% | At or below 30% | Yes | Yes |

The buzzer is driven by Timer_A1 (ACLK divided by 8). When a buzzer condition from the table appears, the system waits five seconds as a confirmation interval against transients. If the condition persists, the buzzer beeps at 0.2 s intervals, and it stops immediately once all buzzer conditions have cleared. Humidity violations and the intermediate high-temperature range (18.0 °C to 23.0 °C) are signaled only by the LEDs and the LCD status text.

The LCD has four screens, selected with the push button: an overview with temperature, light, and humidity; a temperature screen with the fan duty cycle and a status label (OK, high, low, or critical); a light screen; and a humidity screen. The display refreshes once per second and immediately after a button press.

## Experimental results

The project was validated on a bench setup, with one test per variable:

- **Temperature and ventilation (240 s):** the chamber started cooled with ice and was then warmed.
- **Relative humidity (120 s):** humidity was raised and then reduced by controlled drying.
- **Light level (60 s):** the light reaching the LDR was varied by blocking and exposing it.

The plots below were generated from measurements captured from the microcontroller during these experiments and are included in the repository. Times are approximate readings from the plots. See the [report](relatorio.pdf) for the full methodology.

### Temperature and alarm response

![Temperature and digital alarm response](imagens/temp_digital.png)

The test started below the low threshold (about 11 °C to 13 °C), so the temperature LED came on and the buzzer followed after the five-second confirmation interval. Both turned off when the temperature reached 14.0 °C (about 49 s). The LED came on again when the temperature passed 18.0 °C (about 120 s) and stayed on. After crossing 23.0 °C (about 180 s) and peaking near 24.6 °C, the buzzer sounded following the confirmation interval and turned off when the temperature fell to 22.0 °C (about 215 s).

### Temperature and fan PWM response

![Temperature and PWM response](imagens/temp_pwm.png)

The fan stayed at 0% while the chamber was cold and switched to 20% when the temperature reached 14.0 °C. Above 18.0 °C the duty cycle ramped up linearly, reaching 100% at 23.0 °C. When the temperature came back down to 22.0 °C, the duty cycle stepped down to the Heating ramp value and then decreased along with the temperature.

### Relative humidity response

<p>
  <img src="imagens/umidade.png" alt="System block diagram" width="900">
</p>

The test started dry (about 40% RH) with the humidity LED on. The LED turned off at 55% RH, turned on again when humidity exceeded 75% RH (peak of about 83%), and turned off at 70% RH. This shows the two independent hysteresis windows. The buzzer is not involved in humidity alarms.

### Light-level response

<p>
  <img src="imagens/luminosidade.png" alt="System block diagram" width="900">
</p>

The reading stayed near 10%, then rose to about 26% between 10 s and 30 s without triggering any alarm, since it remained below the 35% threshold. When the level exceeded 35% (about 34 s), the LED came on immediately, and the buzzer followed after the five-second confirmation interval. Both turned off when the reading dropped back below the clear threshold.

## Limitations

- The system is a bench prototype and has not been certified or validated for real vaccine storage.
- The fan only ventilates the chamber. There is no active cooling, so the system cannot bring the temperature below the ambient level.
- The temperature thresholds (13.5 °C to 18.0 °C) are parameters set for bench validation and are not a clinical storage specification. Many refrigerated vaccines require roughly 2 °C to 8 °C.
- The DHT11 has limited accuracy and 1% RH resolution, and the LM35 chain has no documented calibration against a reference instrument.
- Thresholds and timing are fixed at compile time, and measurements are not stored or transmitted.


## Getting started

### Requirements

- Code Composer Studio (Theia-based) with MSP430 device support
- MSP430F5529 LaunchPad
- Texas Instruments MSP430 compiler
- The external circuit described in [Hardware](#hardware)

### Open the project

1. Assemble the external sensor and actuator circuit according to the hardware table and pin mapping above. Connect the LaunchPad and the L298N driver to a common ground.
2. Install Code Composer Studio (Theia-based) with MSP430 device support.
3. Import the project directory into the IDE as an existing CCS project.
4. Connect the MSP430F5529 LaunchPad.
5. Build the project and launch a debug session for the MSP430F5529 target.

The repository includes CCS project configuration files and the linker command file. The external circuit must be assembled separately.

### Adjusting thresholds

Temperature, humidity, and light thresholds are defined in `codigo/app/leds.h` (temperatures are in tenths of a degree Celsius, so `135` means 13.5 °C). The buzzer confirmation and beep timings are defined in `codigo/src/buzzer.h`.


## Repository contents

```text
.
├── codigo/                 # Firmware source code
├── imagens/                # Experimental plots
├── relatorio.pdf           # Detailed project report (Portuguese)
├── lnk_msp430f5529.cmd     # Linker command file
├── .ccsproject             # Code Composer Studio project settings
├── .cproject               # Eclipse/CDT project configuration
└── README.md
```

## Future work

Potential extensions identified during the project include wireless telemetry through UART-connected Wi-Fi or Bluetooth modules and non-volatile storage for measurement history and event logging.

## Author

- **Moises de Araújo Altounian**
- Computer Engineering — University of Brasília (UnB)

---

This project was developed for the Microprocessed Systems Laboratory (*Laboratório de Sistemas Microprocessados*) course at the University of Brasília, 2026.
