I got a new Photovoltaic System installed to the roof of my house, and so I was thinking 
about how to switch a simple load like a heater depending on the currently available amount of power.

The sun comes out and shines on the cells. Part of the Energy is used by myself depending on what
loads are currently active in the house. All remaining energy is pushed to the grid for more or less
nothing (currently 7,5 Euro-Cent per kWh). So the idea is to switch an heater (eg. 3kW) whenever the
"leftover"/unused energy of the system exceeds a certain (adjustable value).

My Inverter is a Fronius Symo 10.0-3-M and it supports the readout of Data over Ethernet or WLAN. 
As far as I know all of the Fronius Symo Inverters (and especially the Gen24 devices) support this.
How this works? A CGI-Script on the Inverter receives enquiries via the standard http protocol and answers with a JSON file output.
For details search for "Fronius Solar API" in google.
To test it, just use your browser and try: http://<<<IP-ADDRESS OF INVERTER>>>/solar_api/v1/GetMeterRealtimeData.cgi?Scope=System
So in my case I need to type in: http://192.168.2.151/solar_api/v1/GetMeterRealtimeData.cgi?Scope=System
You should get a JSON-File displayed on your browser, showing some current values of your Inverter.

The Python Script in this repository simply takes the output of this JSON file and processes its content:
1. It creates a Pie Chart and shows some values on a Tkinter GUI visualized on a 3,5" Display. 
2. It switches a GPIO pin depending on the available amount of power. This GPIO is connected to a Relais which switches
a wall plug.

Rough Material List for this Project:
- Raspberry Pi Zero W v1.1 
- 3,5" Display with resistive Touch
- 5V Supply (for Raspberry Pi + Display)
- 12V Supply (for Relais)
- Main Switch
- Wall Plug 
- Power Relais (12V Control)

Pictures:
![1](https://github.com/HansWurstfromBavaria/Photovoltaic-Switch/blob/main/Pictures/DSC00597%20(Mittel).JPG?raw=true)
![2](https://github.com/HansWurstfromBavaria/Photovoltaic-Switch/blob/main/Pictures/DSC00598%20(Mittel).JPG?raw=true)
![3](https://github.com/HansWurstfromBavaria/Photovoltaic-Switch/blob/main/Pictures/DSC00599%20(Mittel).JPG?raw=true)
![4](https://github.com/HansWurstfromBavaria/Photovoltaic-Switch/blob/main/Pictures/DSC00600%20(Mittel).JPG?raw=true)

