# Temperature-Controlled Cooling System

<em>Embedded systems · Temperature sensing · Display systems · Automatic control</em>

## Project overview

This project explores how an Arduino can monitor temperature and use the readings as the input for a cooling system. The intended outcome is a fan that responds to changes in temperature, with an OLED display showing the measured temperature.

The project was motivated by wanting to understand how sensors, microcontrollers and actuators can work together in a practical control system.

## Current progress

The temperature sensor and OLED display have each been connected and tested successfully on the Arduino Uno.

**The automatic fan-control stage is still in development.** The fan has not yet been demonstrated responding to temperature changes, and the sensor and display have not yet been confirmed working together in one integrated program.

## Components and software

- Arduino Uno
- DS18B20 waterproof temperature sensor
- 128 × 64 SSD1306 I²C OLED display (I²C address 0x3C)
- 5.1 kΩ resistor used as the sensor data-line pull-up
- 5 V DC fan (rated 0.20 A) — intended for the cooling stage
- 2N2222 transistor and a diode were considered for the fan driver stage; this stage is not yet confirmed working
- Arduino IDE
- OneWire and DallasTemperature libraries for the DS18B20
- Adafruit GFX and Adafruit SSD1306 libraries for the OLED

## How the system is intended to work

1. The DS18B20 measures the surrounding temperature.
2. The Arduino reads the sensor value.
3. The OLED displays the current temperature.
4. The Arduino uses the temperature reading to determine the required fan output.
5. The fan speed is intended to increase as the measured temperature rises.

Steps 4 and 5 are planned functionality, not completed results.

## Development and testing

### OLED display

The 128 × 64 SSD1306 OLED was connected over I²C and tested using the Adafruit display libraries. A test program successfully displayed startup text, confirming that the display could communicate with the Arduino.

Connection notes:
- GND to GND
- VCC to 5 V
- SCL to A5
- SDA to A4

### DS18B20 temperature sensor

The waterproof DS18B20 was tested using the OneWire and DallasTemperature libraries. The data connection was moved from A2 to digital pin D2 during troubleshooting. A 5.1 kΩ resistor was used as the pull-up because a 4.7 kΩ resistor was not available.

The first tests returned `-127 °C` and reported zero detected devices. I checked the wiring and pin configuration during troubleshooting. The sensor was eventually detected and returned temperature readings.

Connection notes:
- Red to 5 V
- Black to GND
- Yellow (data) to D2

### Fan-control stage

The intended fan is rated at 5 V and 0.20 A. A transistor-based driver and a diode were considered for switching the fan from the Arduino-controlled circuit. The fan-control circuit and temperature-based speed response have not yet been verified, so they are recorded as future development rather than completed features.

## Problems encountered

- **Sensor returned `-127 °C`:** the reading indicated that the Arduino was not receiving a valid sensor measurement.
- **No devices detected:** the library initially reported zero DS18B20 devices.
- **Pin mismatch during testing:** the sensor data connection and the pin defined in the code needed to match. The data connection was moved to D2.
- **Pull-up resistor availability:** a 5.1 kΩ resistor was used instead of the commonly specified 4.7 kΩ value.

The exact cause of the initial sensor errors was not isolated to one component; the issue was resolved through checking the setup and correcting the data-pin arrangement.

## Current evaluation and next steps

The separate OLED and temperature-sensor tests established that the main input and display components can communicate with the Arduino. The project is not yet a complete automatic cooling system.

Next steps:
1. Combine the sensor-reading and OLED-display code into one program.
2. Build and test the fan driver circuit safely.
3. Implement and test temperature-based fan control.
4. Check the response at different measured temperatures.
5. Record test results and make improvements based on those results.

## Photographs

The image section below is ready for photographs. Upload your existing project photographs into the `images` folder using the filenames shown here.

| Photograph | Suggested filename | What it should show |
|---|---|---|
| Overall project / fan | `system-overview.jpg` | The fan and the overall setup |
| OLED display | `oled-display.jpg` | The OLED screen displaying its test output |
| Sensor and wiring | `sensor-and-wiring.jpg` | The DS18B20 and its connections to the Arduino |

Once the files are uploaded, the photographs can be displayed here by adding Markdown image links.

---

*This documentation describes the work completed so far. Planned features are labelled as planned and are not presented as finished results.*
