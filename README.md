<img width="1255" height="630" alt="image" src="https://github.com/user-attachments/assets/4e0e6eb3-c0cc-4d53-835e-a4ed3ed28637" />

# OrphBoard 2.0!!!!
### by Dhairya

***OSHWLAB LINK ->  ***


## What is OrphBoard 2.0? 

OrphBoard 2.0 is the ESP32 equivalent of the original OrphBoard rp2040 dev board. It is designed in EasyEDA and is made in the exact same size and shape as the og OrphBoard and fits in the same case as the og one!!

Now you might be wondering what the "Orph" in OrphBoard means...

Orph stands for Orpheus, Hack Club's mascot.

So yeah, OrphBoard is a custom ESP 32 devboard designed in the shape of a dancing dino featuring the GREAT ORPHEUS HIMSELF just like the original OprhBoard!!!


## The Features -> 

- Uses a ESP32 WROOM 32 micro controller
- CP2102N-A02-GQFN28 (USB 2.0 full-speed, 12 Mbps to UART bridge controller IC) with its own internal power connections rather than drawing power from the ESP32 wroom 32 for the USB to UART bridge.
- AMS1117-3.3 Voltage regulator
- SP0503BAHTG TVS diode array near the USB-C port, paired with USB-C 5.1k-ohm resistors for ESD and voltage protection
- EN and BOOT/FLASH buttons
- GPIO 15 for an LED footprint placed near where orph's eye sits so the led acts as the eye and also can be used to test the board.
- Exact same shape outline andd size so that it cleanly fits in the same case as the original OrphBoard
- ESP_3V3 power traces use 15 mil width (versus 10 mil standard traces) to reduce resistance.
- traces and copper fills kept clear of the antenna area as much as possible to avoid signal interference.


## Repo Structure 

`/production` - the main folder with manufacturing files


`/production/CAD` - the 3d printing manufacturing files


`/production/PCB` - The PCB gerbers (production files)


`/src` - the source files are in this folder


`/src/EasyEDA` - the easyEDA source files


`/src/FreeCAD` - the freeCAD source files


`PCB.step` - the step file with the 3d model of the PCB


`PCB.stl` - the stl file with 3d model of the PCB


`assembly.step` - the step file with the 3d model of Case along with the PCB


`assembly.stl` - the .stl counterpart of `assembly.step`

***Firmware (this is just a small blinking LED script)***


`/LED blinking script` - This is the folder that contains a small `blink.py` micro python code that allows an LED plugged in to gpio15 via a 220-1k ohm resistor to blink in 0.5sec increments.


- `blink.ino` - very tiny micro python code that allows an LED plugged in to gpio15 via a 220-1k ohm resistor to blink in 0.5sec increments.





## Firmware- 

A small C++ code to blink the LED at gpio15.

```
#define LED 15

void setup() {
    pinMode(LED, OUTPUT);
}

void loop() {
    digitalWrite(LED, HIGH);
    delay(500);

    digitalWrite(LED, LOW);
    delay(500);
}
```


# Images

## PCB
### Schematic & Routing


<table>
  <tr align="center">
    <td><img src="https://cdn.hackclub.com/01a2b5f3-261d-7f24-80fe-39fe29ff690a/image.png" width="3000" alt="schematic1"></td>
  </tr>
  
<table>  
  </tr>
  
  <td align="center">
    <center><b> Power Section </b></center> 
    <img src="https://cdn.hackclub.com/01a2b5f3-df53-7d15-bc6a-01acbfbecf2e/image.png" width="500" alt="schematic1">
    <center><b> Front Layer Routing </b></center>  
    <img src="https://cdn.hackclub.com/01a2b5f4-8d1e-7ae6-81d0-e365ef39bae7/image.png" width="1000" alt="PCB front">  
  <td align="center">
     <center><b> The USB C </b></center> 
     <img src="https://cdn.hackclub.com/01a2b5f4-badc-7214-a902-b548b2e76bff/image.png" width="500" alt="schematic1">
     <center><b> Back Layer Routing </b></center>  
     <img src="https://cdn.hackclub.com/01a2b5f4-ec8f-71e4-b529-6a380aba524b/image.png" width="1000" alt="PCB back">
  
  </tr>
  <table align="center">
  <tr align="center">
  <td><img src="https://cdn.hackclub.com/01a2b5f6-1282-754b-8870-f28f2730f3d3/image.png" width="400" alt="ESP32 Wroom 32 Zoom"></td>
  </tr>
  </table>
</table>





## Renders and CAD

<table>
  </tr>
    <td><img src="https://cdn.hackclub.com/01a2b5f6-ec53-76b8-8d8c-8bec7f8811e4/image.png" width="500" alt="Render25"></td>
    <td><img src="https://cdn.hackclub.com/01a2b5f7-5a1c-7655-81e6-60a40ffe1a80/image.png" width="500" alt="Render24"></td>
    <td><img src="https://cdn.hackclub.com/01a2b5f8-f8dd-7549-96f2-1e07626b5eec/image.png" width="500" alt="Render26"></td>
  </tr>
  </tr>
    <td><img src="https://cdn.hackclub.com/01a2b5f9-9a44-7988-988c-d5f9f37ad121/image.png" width="500" alt="Render23"></td>
    <td><img src="https://cdn.hackclub.com/01a2b5f9-fe22-7667-85d0-66ee0898ec73/image.png" width="500" alt="Render22"></td>
    <td><img src="https://cdn.hackclub.com/01a2b5fa-b132-7259-96ab-9b26257d6373/image.png" width="500" alt="Render17"></td>   
  </tr>
   
</table>









## License 
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.



## Credits 

***I used the following for making this project***

- ***[The Original OrphBoard](https://github.com/DhairyaAPImaster/Orph-Board)*** - Well after all this project is just an ESP32 version of it but the shape, outline are the same.
- ***EasyEDA*** - For PCB design
- ***FreeCAD*** - For designing the Case
- ***JLCPCB*** - Will be using to manufacture the PCB
- **[The Original OrphBoard by Me](https://github.com/DhairyaAPImaster/Orph-Board)** - Readme template
- ***HACK CLUB*** - THE MOST CREDIT GOES TO HACK CLUB AS WITHOUT THEM I WOULD PROBABLY HAVE NEVER GOTTEN INTO PCB'S AND HARDWARE SO THANK U.
