- A computer with the Mini4WDChrono software installed.

- An arduino board. The project has been tested with both Arduino UNO, Arduino Nano and Pro Micro.
    - I recommend the Pro Micro because it's smaller, has micro-USB plug, and doesn't require drivers.
    - From the following link, get the Micro USB 3-18V version (the black one)

https://www.aliexpress.com/item/32849563958.html

- 3x laser diodes.

https://www.aliexpress.com/item/32822976597.html

- 3x phototransistor sensors. I'm using TEMT6000 for their slim form factor. Do not use photoresistors, they're slow.

https://www.aliexpress.com/item/32583469115.html

- WS2812B LED strip with 9 LEDs (3 for each lane).
    - Get the "30 IP65" one. 30 means it has 30 LEDS/meter, cut it to 9 LEDs (about 30cm). IP65 means it's silicone coated (looks better)
    - WS2812B and WS2812B-ECO are the same, ECO is slightly less bright but it's more than enough.

https://www.aliexpress.com/item/2036819167.html

- Alternatively, you can simply use three green 5v LEDs, or lilypad boards (one for each lane).

https://www.aliexpress.com/item/32962136265.html

- A magnetic (active) buzzer.

https://www.aliexpress.com/item/32666789405.html

- A straight piece of 3 lane Japan Cup Mini4wd track.

## Optional: shield PCB

Inside the /resources/kicad/pro_micro_shield folder there is a Kicad project for a simple breakout board you can have manufactured for cheap. You can solder an Arduino Pro Micro on it, along with all the lap timer components easily and cleanly. You can also find a 3d-printable case for it inside the 3d_models folder.

![diagram](https://raw.githubusercontent.com/Pimentoso/mini4wdchrono/master/images/shield1.png)

![diagram](https://raw.githubusercontent.com/Pimentoso/mini4wdchrono/master/images/shield2.png)

You can get the shield printed for as low as 2 dollars for 5 of them on JLCPCB.

- Go to https://jlcpcb.com/
- Click "quote now".
- Click "add your gerber file".
- Upload the Archive.zip file you can find inside the /resources/kicad/pro_micro_shield/gerber folder.
- Leave all settings to default, you can change the color if you want. Blue and red are very nice.
- Click "add to cart" and proceed to order.