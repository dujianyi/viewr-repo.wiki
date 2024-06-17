Before proceeding, please make ready the *Code*, and *VIEWRUserData* folders from the repository.

1. Installation of Arduino IDE from [here](https://www.arduino.cc/en/software)
    **Install ESP32 boards manager by going to**
    1. Open File () – Preferences (Windows) | Arduino – Settings (Mac)
    2. Add the following URL to the “Additional boards manager”:
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```
    3. Connect the ESP32 board via a micro-USB cable.
    4. Choose the right port/board by going to Tools - Board (ESP32 - NodeMCU-32S) or Tools – Port

    ‼️ If you cannot see the port, please go to [this link](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) to download and install the latest driver for the ESP32 board, and restart Arduino IDE. 

    ‼️ If you cannot find the ESP32 option in the Broad list, go to Board Manager (Tools – Board:xxx – Board Manager) and search “esp32”, download the board manually (esp32 by Espressif Systems)

    ** Install SubPubClient **
    1. Open Tools - Manage Libraries
    2. Search PubSubClient and install

    ‼️ Please make sure you download the exact package as following, as there are many variants of this package.

2. Open *esp_code.ino* in the *Code* folder with the Arduino IDE
3. Modify the Wi-Fi credentials in the *esp_code.ino* file

    | How wireless network is established | What credentials to use |
    | ----------- | ----------- |
    | If a common router is used | Use the SSID / password for the router |
    | If a hotspot is set up from Raspberry Pi (using `dnsmcq` and `hostapd` following [this](https://www.tomshardware.com/how-to/raspberry-pi-access-point) article) | Use the specified SSID / password set from the configuration step |
    | If a personal hotspot is set up (using a Wi-Fi dongle, or creating from PC/phone) | Use the SSID and password for the hotspot |

    ‼️ How to create hotspots from PC

    Windows: “Network & Internet settings” - “Mobile hotspot”. For newer models, users can still connect to the Internet while using the software.

    Mac: “System Setting” - “General” - “Internet sharing”. Users will not be able to connect to the Internet while using the software.

4. Modify the MQTT configuration using the host intranet IP address. You can check this using ifconfig (Mac) or ipconfig (Windows) from the command line. The IP address should be in the format of 192.168.xx.xx.

    ‼️ In Windows, the hostname for the IP address we need is usually named “Wireless LAN adapter local Area Connection …” 

5. Make sure the Wi-Fi connection is established before loading the *.ino* firmware file
6. Load the firmware to the ESP32 board by clicking Upload () button 


