# C3-Mini-Sensor-LD2410C-Plug-n-Play Adapter

<p>
  <img src="./LD2410C%20Radar-Sensor-Board%20Front.png" alt="LD2410C Radar-Sensor-Board Front" width="48%" />
  <img src="./LD2410C%20Radar-Sensor-Board%20Back.png" alt="LD2410C Radar-Sensor-Board Back" width="48%" />
</p>

Carenuity plug-and-play adapter for the Hi-Link LD2410C 24GHz mmWave human presence radar sensor.
> **Power and logic levels:** the sensor is powered from 5V, while its UART and OUT signals are 3.3V, so it is safe to use with 3.3V microcontrollers.

# Overview 

The LD2410C is a 24GHz millimeter-wave (mmWave) radar module from Hi-Link. 

It uses FMCW radar to detect people in a room, including people who are sitting, lying down or standing still, which ordinary PIR motion sensors often miss.

This PCB carries an LD2410C sensor module and plugs directly into the Carenuity headers. It follows the Wemos D1 Mini form factor, so it allows easy integration with development platforms such as ESP8266 (D1 Mini), C3 Mini, and other 3.3V microcontroller systems, with no jumper wires.

# LD2410C Radar Sensor Features 

- 24GHz mmWave radar (FMCW, 24 to 24.25GHz)
- Detects moving, micro-moving, and stationary people
- Sensing distance up to 5 m, and the distance resolution is 0.75 m
- Detection coverage angle up to  ±60°
- Sensing effect not affected by temperature, brightness, humidity and light changes
- Bluetooth Low Energy (BLE) configuration with the HLKRadarTools app (Android and iOS), enabled by default and can be turned off over UART
- Works behind non-metal enclosures, so it can be hidden inside a case
- 5V supply (the supply must provide at least 200 mA), with an average current of 79 mA
- The module IO output level is 3.3V

# Specifications 

| Parameter | Value |
|---|---|
| Sensor | 	UART, BLE| 
| Interface | Ground | 
| UART default | 256000 baud, 1 stop bit, no parity| 
| Form factor | Wemos D1 Mini |
| Dimensions| 25.6 mm (W) x 28.3 mm (H)| 
| Compatible boards | ESP8266 (D1 Mini), ESP32-C3 Mini, other 3.3V boards |
| PCB version |	V1.1 | 

# Sensor Module Pins 

| Pin | Description |
|---|---|
| TX | 	UART transmit | 
| RX | UART receive | 
| OUT | Presence output: HIGH when a person is detected, LOW when no one is present| 
| GND | Ground |
| VCC| 5V power| 
 
# Typical Wiring

| LD2410C | ESP32-C3 Mini Pin | ESP8266 D1 Mini |
|---|---|---|
| VCC | 5V | 5V | 
| GND | GND | GND | 
| OUT | - | - | 
| RX | TX | TX | 
| TX | RX | RX | 

# Schematic
[LD2410C Adapter Schematic](./LD2410C%20module%20sensor.pdf)

# Configuration

Settings can be changed over UART with Hi-Link's PC tool (baud rate 256000), or over Bluetooth with the **HLKRadarTools** app.

- Stay within about 4 m of the module while connected over Bluetooth.
- If Bluetooth was turned off and UART is not available, turn it back on by powering the module off and on more than 5 times within 2 to 3 seconds.

# Example Usage
LD2410C adapter with a C3 Mini and a 0.96" OLED showing presence detection. 
 ![LD2410C adapter with a C3 Mini and a 0.96" OLED showing presence detection.](./LD2410C%20C3%20Mini%20OLED%20Display.png)

 [Get the OLED example code ](https://github.com/Chumba4209/LD2410C/blob/main/src/main.cpp)

# Applications 

- Smart lighting and occupancy-based automation
- Presence detection for home automation (Home Assistant, ESPHome)
- Home security and intrusion alerts
- Turning off TVs, air conditioners and other appliances when a room is empty
- Appliance Control: Waking up screens and devices when someone is nearby
- safet Systems: Prevent UV lamp activation when humans are nearby.

# Hi-Link Support Files 
[Hi-Link LD2410C Datasheet](https://www.lcsc.com/datasheet/C19723500.pdf?spm=wm.fly.bg.0.pdf___wm.mly.mlk.33-32.ml&lcsc_vid=FVAKUgEEQ1EIAVYCT1BbV1BQRlIMBQEARVVeV10HQlgxVlNRT1FcUlJWR1deVjtW)

# License 
[MIT License](./LICENSE)

# Example Test Code 
> Install the MyLD2410 library (by Iavor Veltchev) from the Arduino Library Manager.

```cpp

#include <MyLD2410.h>


#define RADAR_RX_PIN 20   // C3 Mini pin connected to the LD2410C TX
#define RADAR_TX_PIN 21   // C3 Mini pin connected to the LD2410C RX

#define sensorSerial Serial1

MyLD2410 sensor(sensorSerial);
unsigned long nextPrint = 0;

void setup()
{
    Serial.begin(115200);
    sensorSerial.begin(256000, SERIAL_8N1, RADAR_RX_PIN, RADAR_TX_PIN);
    delay(500);

    Serial.println("LD2410C radar test");

    if (sensor.begin())
    {
        Serial.println("Radar connected");
    }
    else
    {
        Serial.println("Radar not responding");
    }
}

void loop()
{
    if (sensor.check() == MyLD2410::DATA && millis() >= nextPrint)
    {
        nextPrint = millis() + 1000;

        Serial.println(sensor.statusString());

        if (sensor.movingTargetDetected())
        {
            Serial.print("  Moving target at ");
            Serial.print(sensor.movingTargetDistance());
            Serial.println(" cm");
        }

        if (sensor.stationaryTargetDetected())
        {
            Serial.print("  Stationary target at ");
            Serial.print(sensor.stationaryTargetDistance());
            Serial.println(" cm");
        }
    }
}


