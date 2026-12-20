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

## December  20-21   - 3.5 hour
### Routing the PCB 

So I started with routed the differential pair <br> <img width="746" height="766" alt="Screenshot 2026-12-21 004050" src="https://github.com/user-attachments/assets/26482e60-c35a-49b3-a0fb-109d28f08653" />
<br> then I routed the voltage regulator circuit and the oscillator  <br> <img width="613" height="608" alt="Screenshot 2026-12-21 004458" src="https://github.com/user-attachments/assets/de5fa650-1768-466c-9472-caac7c51bd5e" />
<br>
after that I routed the Flash memory <br> <img width="1293" height="633" alt="Screenshot 2026-12-21 005145" src="https://github.com/user-attachments/assets/46de9949-d747-463f-a46b-5e5ccc4b98d6" />
<br> this didn't worked So I routed it back again <br> <img width="1001" height="517" alt="Screenshot 2026-12-21 005320" src="https://github.com/user-attachments/assets/d90eb82f-be94-4fc7-a745-30701666eb73" />
<br>
then I routed more of the left connections and this is how the board looks for now <br><img width="600" height="591" alt="Screenshot 2026-12-21 005351" src="https://github.com/user-attachments/assets/eea435ca-7a51-4dbf-a3a8-5c8a1a9341f2" />
<br>
Then I started routing the RP2040 to the Connectors on the right side <br> <img width="695" height="612" alt="Screenshot 2026-12-21 005610" src="https://github.com/user-attachments/assets/2dfa6620-7213-40d2-92e3-83f2f9d0bbee" />
<br> then I routed all the left side connectors as well <br><img width="783" height="775" alt="Screenshot 2026-12-21 010143" src="https://github.com/user-attachments/assets/50ca70a7-a236-436a-80b2-a45e34b8c97f" />
<br>
then I did more of the miss connections <br><img width="1136" height="625" alt="Screenshot 2026-12-21 010545" src="https://github.com/user-attachments/assets/435300c3-0e39-4d30-87e5-5a8e376dc6cc" />
<br><img width="340" height="416" alt="Screenshot 2026-12-21 010907" src="https://github.com/user-attachments/assets/85d78535-d5cb-4862-a5a9-8b018859c004" />
<br>

and this is how the PCB looks for now <br> <img width="843" height="768" alt="Screenshot 2026-12-21 011030" src="https://github.com/user-attachments/assets/e258a780-62f9-4638-a655-65bce44f6a14" />
<br>
then I added the fillzones onto it and this is how it looks <br><img width="675" height="562" alt="Screenshot 2026-12-21 011136" src="https://github.com/user-attachments/assets/cce34fd0-3df9-47d9-8d7d-4c1cdd9d1fd3" />
<br>


## December  21  -   2.25 hour
###  Solving all the disconnections and DRC the board 
So I had a look onto the board and it had a lot of disconnections
<br><img width="281" height="331" alt="Screenshot 2026-12-21 012234" src="https://github.com/user-attachments/assets/d8bf7144-5ee1-422e-8d94-fa69440829f7" />
<br><img width="896" height="560" alt="Screenshot 2026-12-21 012245" src="https://github.com/user-attachments/assets/4531a1fb-29e9-4324-8f28-2ba78585d544" />
<br> SO I started solving them one by one <br> <img width="1056" height="721" alt="Screenshot 2026-12-21 012255" src="https://github.com/user-attachments/assets/95d57445-fd9c-473b-8d52-b2b6bc78d9d0" />
 <br> <img width="703" height="382" alt="Screenshot 2026-12-21 012558" src="https://github.com/user-attachments/assets/8f2c0b2f-17b6-4a25-965e-74120a0b5e16" />
<br>
and in same way I solved all the disconnections , I had to make changes onto many routs as there wasn't any space to rout but ya in the end I solved all of that after that I DRC the board still there were few errors , So I solved them and this is how the board looks now <br> <img width="708" height="700" alt="Screenshot 2026-12-21 013641" src="https://github.com/user-attachments/assets/47b5084b-f638-41d8-b9cb-64e994e8f853" />
<br><img width="833" height="695" alt="Screenshot 2026-12-21 013339" src="https://github.com/user-attachments/assets/a5ff538d-be5b-4878-aebc-3af0c01f2165" />

<br> <img width="852" height="665" alt="Screenshot 2026-12-21 013352" src="https://github.com/user-attachments/assets/ae4841f7-85ac-4d73-a892-f390a987353a" />
<br><img width="807" height="741" alt="Screenshot 2026-12-21 013400" src="https://github.com/user-attachments/assets/25cfde56-f0fe-4bd5-8339-68f0a8e773ff" />

## December  21  -   1.0 hour
###  added everthing to  github and BOM/README

So I organized ever important file related to the project and pushed it onto github then I made the BOM.csv and then made the proper readme 
<br><img width="1862" height="922" alt="Screenshot 2026-12-21 022009" src="https://github.com/user-attachments/assets/812d45d4-df51-46f6-9ecc-b408852ae4cc" />
<br>

### Doing research about RP2040 -   2.25 hour
### Making the Schematics  -   5.25 hour
### Making the PCB Layout  -    3.5 hour
### Finalizing the PCB Layout  -   0.75 hour
### Routing the PCB  - 3.5 hour
###  Solving all the disconnections and DRC the board -   2.25 hour
###  added everthing to  github and BOM/README -   1.0 hour
### Total - 18.5 hour


