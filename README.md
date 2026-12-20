# RP2040-Devboard

<img width="833" height="695" alt="Screenshot 2026-12-21 013339" src="https://github.com/user-attachments/assets/c57dbf5f-dccb-4e04-81db-cbdf4d815888" />

So I made a custom RP2040 Devboard , which is compact in size and has 2 sets of 9 connectors on each side . The board holds an 3.3V Voltage regulator "MCP1700x330xxTT0"
and the main MCU is the RP2040 chip , we also have a dedicated flash memory and oscillator for it . The board also has a inbuilt LED connected to pin Gpio 18 and holds Boot button as well. The PCB was designed on Kicad. 

### Features
- Based on RP2040 Chip
- compact design
- "MCP1700x330xxTT0" as 3.3V Voltage regulator
- Has 2 set of 9 connector one on each side
- has an inbuilt LED 


## BOM

| Name | Description | Quantity | Total Price (USD) | Link |
|---|---|---:|---:|---|
| 1uF (CL05A105KA5NQNC) | 1uF, 25V, X5R ±10%, 0402 MLCC; Samsung Electro-Mechanics; C1; JLCPCB C52923 | 20 | $0.0860 | [JLCPCB](https://jlcpcb.com/partdetail/53938-CL05A105KA5NQNC/C52923) |
| 10uF (CL10A106KP8NNNC) | 10uF, 10V, X5R ±10%, 0603 MLCC; Samsung Electro-Mechanics; C13, C14; JLCPCB C19702 | 20 | $0.2120 | [JLCPCB](https://jlcpcb.com/partdetail/20411-CL10A106KP8NNNC/C19702) |
| 33pF (0402CG330J500NT) | 33pF, 50V, C0G ±5%, 0402 MLCC; FH; C15, C16; JLCPCB C1562 | 20 | $0.0320 | [JLCPCB](https://jlcpcb.com/partdetail/1914-0402CG330J500NT/C1562) |
| 0.1uF (CL05B104KO5NNNC) | 100nF, 16V, X7R ±10%, 0402 MLCC; Samsung Electro-Mechanics; C17, C2, C3; JLCPCB C1525 | 21 | $0.0693 | [JLCPCB](https://jlcpcb.com/partdetail/1877-CL05B104KO5NNNC/C1525) |
| LED (MHT126UGCT) | 0201 indicator LED; MEIHUA; D1; JLCPCB C55613447 | 20 | $0.6140 | [JLCPCB](https://jlcpcb.com/partdetail/MEIHUA-MHT126UGCT/C55613447) |
| 5.1K (0402WGF5101TCE) | 5.1kΩ, 50V, 0402 thick-film resistor, ±1%; UNI-ROYAL; R1, R2; JLCPCB C25905 | 20 | $0.0160 | [JLCPCB](https://jlcpcb.com/partdetail/26648-0402WGF5101TCE/C25905) |
| 27Ω (0402WGF270JTCE) | 27Ω, 50V, 0402 thick-film resistor, ±1%; UNI-ROYAL; R3, R4; JLCPCB C25100 | 20 | $0.0240 | [JLCPCB](https://jlcpcb.com/partdetail/25843-0402WGF270JTCE/C25100) |
| 1K (0402WGF1001TCE) | 1kΩ, 50V, 0402 thick-film resistor, ±1%; UNI-ROYAL; R5, R6; JLCPCB C11702 | 20 | $0.0200 | [JLCPCB](https://jlcpcb.com/partdetail/12256-0402WGF1001TCE/C11702) |
| 10K (0402WGF1002TCE) | 10kΩ, 50V, 0402 thick-film resistor, ±1%; UNI-ROYAL; R7; JLCPCB C25744 | 20 | $0.0180 | [JLCPCB](https://jlcpcb.com/partdetail/26487-0402WGF1002TCE/C25744) |
| 1K (1RC0201J0102) | 1kΩ, 0201 chip resistor; SAE; R8; JLCPCB C54530604 | 20 | $0.0240 | [JLCPCB](https://jlcpcb.com/partdetail/SAE-1RC0201J0102/C54530604) |
| SW_Push (DSIC01LSGET) | Black SPST slide/rocker SMD DIP switch; DongGuan KINGTEK; SW1; JLCPCB C54948 | 5 | $2.1900 | [JLCPCB](https://jlcpcb.com/partdetail/55973-DSIC01LSGET/C54948) |
| RP2040 | Raspberry Pi RP2040 MCU, 12-bit, 133MHz, LQFN-56 (7×7mm); U1; JLCPCB C2040 | 2 | $2.1622 | [JLCPCB](https://jlcpcb.com/partdetail/RaspberryPi-RP2040/C2040) |
| MCP1700x-330xxTT (MCP1700-3002E/TO) | Microchip LDO linear voltage regulator, TO-92-3; U2; JLCPCB C185558 | 2 | $0.9346 | [JLCPCB](https://jlcpcb.com/partdetail/MicrochipTech-MCP1700_3002ETO/C185558) |
| W25Q16JVUXIQTR (W25Q16JVUXIQ) | Winbond 16Mbit SPI NOR flash, 2.7–3.6V, USON-8; U4; JLCPCB C2843335 | 2 | $2.9340 | [JLCPCB](https://jlcpcb.com/partdetail/WinbondElec-W25Q16JVUXIQ/C2843335) |
| 12MHz crystal | CIJIN SMD3225-4P, 12MHz crystal, ±10ppm; Y1; JLCPCB C55155400 | 6 | $0.3744 | [JLCPCB](https://jlcpcb.com/partdetail/C55155400) |


## Assembly and Other Costs
| Item | Description | Quantity | Total Price (USD) |
|---|---|---:|---:|
| Setup Fee | JLCPCB PCBA setup fee | 1 | $25.75 |
| Stencil | Solder paste stencil fee | 1 | $8.27 |
| Panel | Panel fee | 1 | $0.00 |
| Large Size | Large PCB size fee | 1 | $0.00 |
| Feeders Loading Fee | SMT feeder loading fee | 1 | $21.70 |
| SMT Assembly | SMT assembly labor fee | 1 | $0.96 |
| Hand-soldering Labor Fee | Hand-soldering labor fee | 1 | $3.61 |
| Manual Assembly | Manual assembly fee | 1 | $0.10 |
| Packaging Fee | Packaging fee | 1 | $0.50 |
| Shipping | Shipping charge | 1 | $11.75 |
| **Grand Total** ||| **$82.35** |



## Schematics
<img width="943" height="552" alt="Screenshot 2026-12-21 015226" src="https://github.com/user-attachments/assets/c10df18c-035d-463f-a7f2-fb87c30ebc87" />

## PCB
<img width="708" height="700" alt="Screenshot 2026-12-21 013641" src="https://github.com/user-attachments/assets/2565f7f5-65d1-424b-88a6-af8252ac2848" />

## CAD
<img width="807" height="741" alt="Screenshot 2026-12-21 013400" src="https://github.com/user-attachments/assets/d9483e1c-da6c-4b2b-91e4-6ba897cfea1d" />
<img width="833" height="695" alt="Screenshot 2026-12-21 013339" src="https://github.com/user-attachments/assets/192819d8-e8a6-4aaa-8c39-21255184a99c" />
