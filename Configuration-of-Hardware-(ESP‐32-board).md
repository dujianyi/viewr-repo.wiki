Before proceeding, please make ready the *Code*, and *VIEWRUserData* folders from the repository.

Part 1: Configuration of Hardware (ESP-32 board)

- Installation of Arduino IDE from [here](https://www.arduino.cc/en/software)
-- Install ESP32 boards manager by going to:
-- Open File () – Preferences (Windows) | Arduino – Settings (Mac)
-- Add the following URL to the “Additional boards manager”:
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```
•	Connect the ESP32 board via a micro-USB cable.
•	Choose the right port/board by going to Tools - Board (ESP32 - NodeMCU-32S) or Tools – Port
  If you cannot see the port, please go to [this link](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) to download and install the latest driver for the ESP32 board, and restart Arduino IDE. 
  If you cannot find the ESP32 option in the Broad list, go to Board Manager (Tools – Board:xxx – Board Manager) and search “esp32”, download the board manually (esp32 by Espressif Systems)
b.	Install SubPubClient
•	Open Tools - Manage Libraries
•	Search PubSubClient and install
  Please make sure you download the exact package as following, as there are many variants of this package.