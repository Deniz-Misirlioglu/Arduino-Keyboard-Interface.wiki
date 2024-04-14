# Arduino-Keyboard-Interface

This project was created to interface a PS/2 keyboard with an Arduino. With this library, users are able to connect a PS/2 keyboard to an Arduino Microcontroller and obtain the value at each individual key press. The PS/2 keyboard consists of a 4 pin layout {GND, 5V, Clock, Data}. When a key is pressed and released, reading 11 bits from the data pin determines which specific key was pressed. In this library, the value for all basic keys on a keyboard where mapped to a char value.
<p align="center">
<a href="https://ibb.co/QrkTtJR"><img src="https://i.ibb.co/t8zvFHt/Screenshot-2024-03-10-152415.png" width="500" height="350" /></a></p>  
The figure above shows the 11 bits transmitted from the keyboard on each keypress. On each low pulse of the clock, the data value is read and gives a binary value specific to the key press

## **Specifics**
In this project a DELL PS/2 US 104-Key was used to interface with.  
**NOTE** Using a different PS/2 keyboard might produce different binary values from this one depending on the year and model and might not function correctly with this program.  
<p align="center">
<img src="https://i.ebayimg.com/images/g/j7oAAOSwDNdV3M7-/s-l1200.webp" alt="drawing" width="500" height="350"/>
</p>

## **Connecting the Keyboard**
The keyboard was connected to the Arduino using this adapter a PS/2 to USB -> USB to wires adapter,  found on amazon. However let it be noted that this is not required as one could cut the cable and obtain each individual pin connection.  Connecting the red wire to 5V, the black wire to GND, and the green wire (Data Pin) to A3, and the white wire (Clock) to pin 4.  

<p align="center">
<img src="https://m.media-amazon.com/images/I/31PINs3wouS._SS142_.jpg" alt="drawing" width="200" height="200"/>
<img src="https://m.media-amazon.com/images/I/61kXRyUlNFL._SX522_.jpg" alt="drawing" width="200" height="200"/>
</p>

## **Interrupt Pin Variables**

* PCICR |= (1 << PCIE1);    // Enable PCIE1 (Pin Change Interrupt Enable 1)
*  PCMSK1 |= (1 << PCINT12); // Enable PCINT12 (corresponding to A4)

## Obtaining Data

Data was obtained by looping through the 11 transmitted bits on keypress and reading signal at low clock pulse.
Data was stored in a val variable.

```
uint16_t val = 0;

for (int i = 0; i < 11; i++)
    {
        while (bit_is_set(PINC, 4));       // Wait for PINC4 to be high
        val |= (bit_is_set(PINC, 3) << i); // Read PINC3 and store in 'val'
        while (bit_is_clear(PINC, 4));
    }
```

## Mapping Data

By passing the value into a switch statement, 2 flags are checked that determine if the user was holding the shift key down, and when a key was pressed and released. 
The value is then passed into the mapKeyCodeToChar() function with the shiftIsActive flag.
```
switch (val)
    {
    case 18:
    case 12576:
        //CASE TO DETERMINE IF shiftIsActive
    case 16128:
        //CASE TO DETERMINE IF A KEY HAS BEEN PRESSED AND RELEASED

    default: // any other key
        if (nextIsReleased == 0)
        {

            char asii = mapKeyCodeToChar(val, shiftIsActive);
        }
```

## Mapping Switch Statement

When the mapKeyCodeToChar function is called the value of the key is passed into another switch statement and returns the specific char.
The ternary is used with the shiftIsActive flag to determine if the key was pressed while holding shift.


``` switch (keyCode)
    {
    case 8848:
        character = shiftIsActive ? ' ' : ' ';
        break;

    case 8640:
        character = shiftIsActive ? 'A' : 'a';
        break;
    ...
    ...

return character;
```

## Video Demo
In this video I demo the keyboard and show the serial monitor updating while pressing the keyboard <a href = "https://www.youtube.com/watch?v=Ci08scnp2Ew"> Link </a>

## Sources
Here are some of the sources I used in this project and would recommend taking a look at them for deeper understanding.  

* https://www-ug.eecg.toronto.edu/msl/nios_devices/datasheets/PS2%20Keyboard%20Protocol.htm  
  
* <a href = "https://www.youtube.com/watch?v=waeLQvtQZoU"> [Easy Arduino PS/2 Keyboard Read Out](https://www.youtube.com/watch?v=waeLQvtQZoU)</a>  
  
* <a href = "https://www.youtube.com/watch?v=Bv_zbPUtAuQ"> [How to Connect a PC Keyboard to an Arduino?](https://www.youtube.com/watch?v=Bv_zbPUtAuQ)</a>