## December  18  -   2.25 hour
### Doing research about RP2040 
So I went online and did a bit of research about how rp2040 works , what are the important components necessary for it and how does it work . The official datasheet was a bit too lengthy  https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-3-rp2040-datasheet.pdf  so I considered this one https://static.chipdip.ru/lib/867/DOC027867536.pdf . Now after this I will start with making the schematics <br> <img width="1722" height="897" alt="image" src="https://github.com/user-attachments/assets/00f546fc-69de-41dc-a04e-537efe676ef4" />
 <br> 

## December  19  -   5.25 hour
### Making the Schematics 

So Now I started with making the schematics for the Rp2040 Dev board. So First I made the USB-C interface <br><img width="317" height="356" alt="image" src="https://github.com/user-attachments/assets/9c59fe73-c4f4-408a-9fa0-aba2f7dee63e" />
<br> then I made the 3.3V Voltage regulator <br> <img width="267" height="172" alt="image" src="https://github.com/user-attachments/assets/ddac1828-5179-4dab-b225-18d245774169" />
<br>

after that I made the circuit for the flash memory using IC "W25Q16JVUXIQ TR" <br><img width="467" height="287" alt="image" src="https://github.com/user-attachments/assets/68d29232-4fa5-4d49-af94-dcc29d4372ee" />
<br>

then after that I added the crystal oscillator circuit and the decoupling capacitors <br> <img width="371" height="332" alt="image" src="https://github.com/user-attachments/assets/edf9aba7-bea4-4c5b-9716-a8ec32637182" />
<br> 

then I added the RP-2040 symbol and added all the important labels onto it after that I added 2 set of 9 pin connectors and added labels onto it in such a manner that it turns out to be ease for us while we rout <br><img width="702" height="437" alt="image" src="https://github.com/user-attachments/assets/56ea58da-da95-4db9-bd55-0d85f7c22087" />
<br>

