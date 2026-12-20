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

## December  20  -   3.5 hour
### Making the PCB Layout 

So I started up with the PCB layout and this is how it looked <br> <img width="346" height="363" alt="Screenshot 2026-12-20 215407" src="https://github.com/user-attachments/assets/54a571a6-cc4b-4b99-9a89-990abe640675" />
<br>
Then I started organizing components to it's circuits . first I organized the USB-C and connectors <br><img width="410" height="475" alt="Screenshot 2026-12-20 215838" src="https://github.com/user-attachments/assets/4463af2f-e7d8-4b62-988d-dc641b1d960a" />
<br> then I went with few changes but it didn't worked out <br><img width="352" height="415" alt="Screenshot 2026-12-20 215915" src="https://github.com/user-attachments/assets/c49ef97e-aeec-43aa-b646-33bbd4ac80ea" />
<br> then I made the circuit of each set of components  and this is how it looks <br><img width="780" height="557" alt="Screenshot 2026-12-20 220555" src="https://github.com/user-attachments/assets/3a5861db-5e74-44eb-8a21-895751eb5b13" />
<br>
then one by one I started organizing the componts onto the PCB set . First I added the oscillator circuit   <br><img width="437" height="573" alt="Screenshot 2026-12-20 220829" src="https://github.com/user-attachments/assets/f153e255-9d87-4a7c-a2da-aab109dc41c2" />
 <br> then the voltage regulator <br>  <img width="472" height="508" alt="Screenshot 2026-12-20 220943" src="https://github.com/user-attachments/assets/690996f9-8f04-4b3b-8c51-f12d83f73fc8" /> then rest of the flash and other things <br><img width="467" height="528" alt="Screenshot 2026-12-20 221401" src="https://github.com/user-attachments/assets/1bd7d532-3573-45d1-9e5a-323b645a7902" />
<br> and after few more changes this is how it looks finally because I had to look out for space for clean routs as well <br><img width="516" height="515" alt="Screenshot 2026-12-20 222013" src="https://github.com/user-attachments/assets/60900a19-7f77-4762-8a18-4fa0085c5892" />
<br>

## December  20  -   0.75 hour
### Finalizing the PCB Layout

So First I added the boundary and curved it edges then I started adding text Infront of each connector pin specifying which connection it is connected to then after all that I added a text LOGO in the back side and this is the final look. <br> <img width="552" height="648" alt="Screenshot 2026-12-20 225936" src="https://github.com/user-attachments/assets/2879c738-2d54-40dc-b21d-964c50f3d634" />
<br><img width="577" height="650" alt="Screenshot 2026-12-20 225945" src="https://github.com/user-attachments/assets/48c2f132-9337-4469-b063-41a6b91530f9" />
<br><img width="730" height="758" alt="Screenshot 2026-12-20 225954" src="https://github.com/user-attachments/assets/e0a3a355-6998-4ea1-b770-2ed2ba3a41dc" />


<br><br><br><br>
