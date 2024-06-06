### Home

---

## Welcome to the LoRa-E5 Library for ESP32 Wiki

This Wiki provides detailed documentation on how to use the LoRa-E5 Library with ESP32. Here, you will find information on installation, usage, API details, troubleshooting, and contributing to the project.

### Table of Contents
- [Home](https://github.com/yourusername/LoRa_E5_Library/wiki)
- [Installation](https://github.com/yourusername/LoRa_E5_Library/wiki/Installation)
- [Getting Started](https://github.com/yourusername/LoRa_E5_Library/wiki/Getting-Started)
- [API Reference](https://github.com/yourusername/LoRa_E5_Library/wiki/API-Reference)
- [Examples](https://github.com/yourusername/LoRa_E5_Library/wiki/Examples)
- [Troubleshooting](https://github.com/yourusername/LoRa_E5_Library/wiki/Troubleshooting)
- [Contributing](https://github.com/yourusername/LoRa_E5_Library/wiki/Contributing)

---

### Installation

---

## Installation

Follow these steps to install the LoRa-E5 Library for ESP32.

### Prerequisites

- Arduino IDE
- ESP32 board
- LoRa-E5 module
- Git

### Steps

1. **Clone the Repository**

   Open your terminal and navigate to the Arduino libraries directory.

   ```bash
   cd ~/Documents/Arduino/libraries
   git clone https://github.com/sajeevanveeriah/LoRa_E5_Library.git
   ```

2. **Restart Arduino IDE**

   If the Arduino IDE was open, restart it to recognize the new library.

3. **Install Dependencies**

   Ensure you have the necessary dependencies installed. This library relies on the standard Arduino libraries.

---

### Getting Started

---

## Getting Started

This guide will help you get started with the LoRa-E5 Library for ESP32.

### Connecting Hardware

- **ESP32**
- **LoRa-E5 Module**

### Example Setup

Connect the LoRa-E5 module to the ESP32 using UART. Define the RX and TX pins in your sketch.

### Basic Example

Here is a basic example sketch:

```cpp
#include <LoRa_E5.h>

// Define the serial interface for LoRa-E5
#define LORA_SERIAL Serial1
#define BAUD_RATE 9600
#define RX_PIN 16
#define TX_PIN 17

LoRa_E5 lora(LORA_SERIAL, BAUD_RATE);

void setup() {
    Serial.begin(115200);
    LORA_SERIAL.begin(BAUD_RATE, SERIAL_8N1, RX_PIN, TX_PIN);
    delay(1000); // Allow some time for the module to initialize

    lora.begin();
    lora.initializeModule();
    
    String devEUI = "0000000000000000"; // Replace with your DevEUI
    String appEUI = "0000000000000000"; // Replace with your AppEUI
    String appKey = "00000000000000000000000000000000"; // Replace with your AppKey
    lora.joinNetwork(devEUI, appEUI, appKey);
}

void loop() {
    String data = "HelloWorld"; // Your data in HEX format
    lora.sendMessage(data);
    delay(10000); // Wait for 10 seconds before sending the next message
}
```

### Upload the Sketch

1. Connect your ESP32 to your computer.
2. Open the Arduino IDE.
3. Paste the above sketch into the IDE.
4. Select the correct board and port.
5. Upload the sketch.

---

### API Reference

---

## API Reference

### LoRa_E5 Class

#### Constructor

```cpp
LoRa_E5(HardwareSerial &serial, uint32_t baud);
```

- `serial`: The HardwareSerial instance (e.g., Serial1).
- `baud`: The baud rate for serial communication.

#### Methods

- **begin()**

  Initializes serial communication with the specified baud rate.

  ```cpp
  void begin();
  ```

- **sendATCommand(String command)**

  Sends an AT command to the LoRa-E5 module.

  ```cpp
  void sendATCommand(String command);
  ```

- **readResponse()**

  Reads the response from the LoRa-E5 module.

  ```cpp
  String readResponse();
  ```

- **initializeModule()**

  Initializes the LoRa-E5 module.

  ```cpp
  void initializeModule();
  ```

- **joinNetwork(String devEUI, String appEUI, String appKey)**

  Joins a LoRaWAN network using the provided device EUI, application EUI, and application key.

  ```cpp
  void joinNetwork(String devEUI, String appEUI, String appKey);
  ```

- **sendMessage(String data)**

  Sends a message over the LoRaWAN network.

  ```cpp
  void sendMessage(String data);
  ```

---

### Examples

---

## Examples

### Basic Example

```cpp
#include <LoRa_E5.h>

// Define the serial interface for LoRa-E5
#define LORA_SERIAL Serial1
#define BAUD_RATE 9600
#define RX_PIN 16
#define TX_PIN 17

LoRa_E5 lora(LORA_SERIAL, BAUD_RATE);

void setup() {
    Serial.begin(115200);
    LORA_SERIAL.begin(BAUD_RATE, SERIAL_8N1, RX_PIN, TX_PIN);
    delay(1000); // Allow some time for the module to initialize

    lora.begin();
    lora.initializeModule();
    
    String devEUI = "0000000000000000"; // Replace with your DevEUI
    String appEUI = "0000000000000000"; // Replace with your AppEUI
    String appKey = "00000000000000000000000000000000"; // Replace with your AppKey
    lora.joinNetwork(devEUI, appEUI, appKey);
}

void loop() {
    String data = "HelloWorld"; // Your data in HEX format
    lora.sendMessage(data);
    delay(10000); // Wait for 10 seconds before sending the next message
}
```

### Advanced Example

(Include a more complex example here.)

---

### Troubleshooting

---

## Troubleshooting

### Common Issues

1. **No Response from Module**

   Ensure that the serial connection is correct and the baud rate is set properly. Verify the connections between the ESP32 and the LoRa-E5 module.

2. **Failed to Join Network**

   Double-check the provided DevEUI, AppEUI, and AppKey. Ensure that they are correct and match the ones registered with your LoRaWAN network.

### Debugging Tips

- Use the Serial Monitor to check the responses from the module.
- Add delays between commands to ensure the module has enough time to process them.
- Verify power supply and connections.

---

### Contributing

---

## Contributing

We welcome contributions to the LoRa-E5 Library for ESP32! 

### How to Contribute

1. Fork the repository on GitHub.
2. Clone your fork to your local machine.

   ```bash
   git clone https://github.com/yourusername/LoRa_E5_Library.git
   ```

3. Create a new branch for your feature or bug fix.

   ```bash
   git checkout -b my-new-feature
   ```

4. Make your changes.
5. Commit your changes.

   ```bash
   git commit -m "Add some feature"
   ```

6. Push to the branch.

   ```bash
   git push origin my-new-feature
   ```

7. Create a new Pull Request on GitHub.

### Reporting Issues

If you find any issues or have suggestions for improvements, please open an issue on GitHub.
