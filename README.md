# ESP32 WiFi LED Control

A simple ESP32 project that creates a web server to control an LED remotely over WiFi. The device connects to your WiFi network and serves HTTP endpoints to turn an LED on/off via web requests.

## Features

- **WiFi Connection**: Automatically connects to your WiFi network
- **Web Server**: Built-in HTTP server with multiple endpoints
- **LED Control**: Remote control of an LED via HTTP requests
- **Auto-reconnect**: Automatically reconnects to WiFi if connection is lost
- **Simple API**: Easy-to-use REST endpoints for LED control

## Hardware Requirements

- ESP32 development board
- LED (optional - uses built-in LED on GPIO 2)
- Resistor (220Ω recommended if using external LED)
- Breadboard and jumper wires (if using external components)

## Wiring

The project uses GPIO 2 by default, which is typically connected to the built-in LED on most ESP32 development boards. If you want to use an external LED:

```
ESP32 GPIO 2 --> 220Ω Resistor --> LED Anode (+)
LED Cathode (-) --> ESP32 GND
```

## Software Requirements

- ESP-IDF (Espressif IoT Development Framework)
- ESP32 toolchain

## Configuration

Before flashing the firmware, update the WiFi credentials in `main/main.c`:

```c
#define WIFI_SSID      "your_wifi_network"
#define WIFI_PASS      "your_wifi_password"
```

## Building and Flashing

1. Set up the ESP-IDF environment:
   ```bash
   . $HOME/esp/esp-idf/export.sh
   ```

2. Configure the project (optional):
   ```bash
   idf.py menuconfig
   ```

3. Build the project:
   ```bash
   idf.py build
   ```

4. Flash to ESP32:
   ```bash
   idf.py -p /dev/ttyUSB0 flash monitor
   ```

## API Endpoints

Once the ESP32 connects to WiFi, it will log its IP address. You can then access these endpoints:

### GET /
- **Description**: Welcome message
- **Response**: "I love you bebi"
- **Example**: `http://192.168.1.100/`

### GET /led/on
- **Description**: Turns the LED on
- **Response**: "LED is ON"
- **Example**: `http://192.168.1.100/led/on`

### GET /led/off
- **Description**: Turns the LED off
- **Response**: "LED is OFF"
- **Example**: `http://192.168.1.100/led/off`

## Usage Examples

### Using curl:
```bash
# Turn LED on
curl http://192.168.1.100/led/on

# Turn LED off
curl http://192.168.1.100/led/off

# Get welcome message
curl http://192.168.1.100/
```

### Using a web browser:
Simply navigate to the ESP32's IP address followed by the desired endpoint:
- `http://192.168.1.100/led/on`
- `http://192.168.1.100/led/off`

## Monitoring

To monitor the device logs and see the assigned IP address:

```bash
idf.py monitor
```

Look for a log message like:
```
I (12345) wifi: Got IP: 192.168.1.100
```

## Customization

### Change LED Pin
To use a different GPIO pin, modify the `LED_PIN` definition:
```c
#define LED_PIN       GPIO_NUM_5  // Change to desired pin
```

### Add More Endpoints
You can easily add more endpoints by:
1. Creating a new handler function
2. Defining a new `httpd_uri_t` structure
3. Registering it with `httpd_register_uri_handler()`

### Modify Response Messages
Change the response strings in the handler functions to customize the API responses.

## Troubleshooting

### WiFi Connection Issues
- Verify WiFi credentials are correct
- Ensure the network is 2.4GHz (ESP32 doesn't support 5GHz)
- Check if the network has MAC address filtering enabled

### Cannot Access Web Server
- Confirm the ESP32 has obtained an IP address (check serial monitor)
- Ensure your device is on the same network as the ESP32
- Try accessing the IP address directly instead of using domain names

### LED Not Working
- Verify GPIO pin connections
- Check if the LED is properly oriented (anode/cathode)
- Ensure the resistor value is appropriate for your LED

## License

This project is open source and available under the MIT License.

## Contributing

Feel free to fork this project and submit pull requests for improvements or bug fixes.
