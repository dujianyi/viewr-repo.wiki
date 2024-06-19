# Overview
You may still have a few more questions regarding to everything of VIEWR. Here summarizes some frequently asked questions from the alpha users and answers. 


# Manufacturing
**Q: Do I need to use a PCB? Can I wire everything on a breadboard?**<br>
A: Yes you can wire everything on a breadboard. However, it is recommended to use a PCB for better manufacturing quality and reliability. If you insist wiring your components on a breadboard, make sure to choose the correct microstepping wiring according to the following table. 
![alt text](figures/faq-2.png)

**Q: Do I need to use this specific ESP-board?** <br>
A: Essentially, yes. However, you can use any ESP-32 board that is compatible with the VIEWR software. You need to figure out which driver is needed. 

# Assembly
**Q:What if the serial monitor scrambles**
A: Possibly bad baud rates: use 115200 or 9600 strictly in the code and in the Arduino interface. 


# Configuration of Hardware (ESP-32 board)
**Q: Can I access the interface from a mobile device or even at home?**<br>
A: Yes! In fact, this is one of the main reasons why we built VIEWR. Thanks to the wireless network and web-hosted interface, you can access VIEWR from anywhere with a web browser. Here is what you need to input to the address bar depending what device you are using or which network you are connected to
| Device | Network connected | Address to access VIEWR | Note |
| --- | --- | --- | --- |
| PC/Laptop that hosts Docker Image | Router | `localhost:1880/ui` | Router `1880` port needs to be enabled |
| Phone or other PC that does not host Docker Image | Router | `[Host intranet address]:1880/ui`| * Router `1880` port needs to be enabled <br> * host computer needs to keep running |
| Phone or other PC that does not host Docker Image[^1] | Data/Outside network | `[Host public IP Address]:1880/ui`| * Router `1880` port needs to be enabled <br> * host computer needs to keep running <br> * A static IP address is assigned to the host|

[^1] A static IP address can be requested from the university IP department. Due to the static nature, a non-PC host that keeps running consistently, such as a Raspberry Pi, may be more suitable for this use case.

# Configuration of Interface from Docker Image 

**Q:**
A: 


