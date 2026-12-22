# Digi PortServer TS console cables

The Digi PortServer TS (and Digi One TS, and Digi's multiport cards with RJ-45 ports) has RJ-45 serial ports. These two Digi parts connect them to the usual console ports: an RJ-45 console port on a switch, and a PC's DB-9 serial port. New, they cost about $28-35 each (December 2026), so here are their pinouts, from Digi's own documents, to make them yourself.

Turn ALTPIN on for each Digi port that uses them. With ALTPIN, pin 1 of the Digi's RJ-45 is DCD; without it, pin 1 is DSR. Digi's pin numbering is the standard RJ-45 one: hold the plug with the gold contacts facing you and the latch underneath, and pin 1 is on the left.

## 76000631: RJ-45 to an RJ-45 console port (Cisco style)

A 6-foot RJ-45 to RJ-45 crossover cable for Cisco and Sun Netra console ports (76000632 is an 8-pack, 76000633 a 16-pack). The cable is labeled "(1P)63000222-02". It also fits switches that copy Cisco's console pinout: it has worked with a Mellanox SN2700, a QNAP QSW-M408 and an Arista DCS-7124SX. It is not a network crossover cable, and its two ends are not interchangeable: label them "Digi" and "device".

| Digi pin | Digi signal | direction | Console signal | Console pin |
|---|---|---|---|---|
| 1 | DCD | ← | DTR | 2 |
| 2 | RTS | → | CTS | 8 |
| 3 | GND | ↔ | GND | 4 |
| 4 | TxD | → | RxD | 6 |
| 5 | RxD | ← | TxD | 3 |
| 6 | SG | ↔ | SG | 5 |
| 7 | CTS | ← | RTS | 1 |
| 8 | DTR | → | DSR | 7 |

All eight wires are used. An easy way to make one: crimp the Digi end in standard T568B order, then wire the console end by pin number from the table. Source: Digi's wiring diagram "Digi - Cisco Console Adapter, Altpin RJ-45 to RJ-45" (https://ftp1.digi.com/support/cabling/rj45_8pin_altpin_cisco_rj45_8pin.pdf) and Digi's knowledge base article "What is the pinout of Digi cable 76000631?".

## 76000697: RJ-45 to a PC's DB-9 serial port

The "Digi TS DB9F Console Adapter" (sold as a 4-pack): RJ-45 female (8-pin) to DB-9 female. It plugs onto the PC's serial port, and a standard straight-through network cable runs from it to the Digi port. It uses the PC's RTS for RTS/CTS flow control.

| RJ-45 pin | Digi signal | direction | PC signal | DB-9 pin |
|---|---|---|---|---|
| 1 | DCD | ← | DTR | 4 |
| 2 | RTS | → | CTS | 8 |
| 3 | Ground | ↔ | Ground | shell |
| 4 | TxD | → | RxD | 2 |
| 5 | RxD | ← | TxD | 3 |
| 6 | SG | ↔ | SG | 5 |
| 7 | CTS | ← | RTS | 7 |
| 8 | DTR | → | DCD and DSR | 1 and 6 |

DB-9 pins 1 and 6 are jumpered inside the shell, so the Digi's DTR drives both. Source: the Digi 76000697 data sheet, "Digi TS, RJ-45 to DB-9 Console Adapter".
