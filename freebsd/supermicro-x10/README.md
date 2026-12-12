# Supermicro X10DRi and X10DRi-T: cooling the add-in cards

These boards (one or two Xeon E5-2697A v4, 145 W each) run here in three 2U chassis: an SC216 (24 × 2.5" bays, three fans), an 825TQ (8 × 3.5", three fans) and an 823TQ (6 × 3.5", four fans). Each carries an NVIDIA ConnectX-5 with a 100G optic and an Intel XXV710, and two of them a Chelsio T6 as well.

## How the BMC runs the fans

The board splits its fans into two zones: FAN1 to FAN6 for the CPUs, and FANA and FANB for the add-in cards. In the SC216 the zones match the airflow: FAN1 and FAN2 sit over the CPUs and FANA over the cards. The BMC sets both zones from its own sensors (the CPUs, the PCH, and on an X10DRi-T the onboard 10G chip); it can't see the cards. Its modes:

- Optimal and Standard keep the card zone low: about 20% here, even with the ConnectX chip at 169°F under load.
- Heavy IO raises it: to 52-57% on an X10DRi. On the X10DRi-T boards both zones ran at 77-82%, apparently from the 10G chip's sensor.
- Full runs every fan at 100%, and it's the only mode in which the BMC keeps a duty set by hand (raw 0x30 0x70 0x66 0x01 <zone> <duty>). `smfan` uses it.

## Results

One machine (825 chassis) under the same load, 8 TCP streams each way at about 80 Gbit/s; the last row has a faster card fan (below). "fan" is the card fan's duty; room, optic and chip are the actual readings, and the two rises are the optic and chip minus the room, which compares the modes as if the room had been the same:

| fan mode | fan | room | optic | chip | optic rise | chip rise |
|---|---:|---:|---:|---:|---:|---:|
| Optimal | 20% | 63°F | 118°F | 169°F | +55°F | +106°F |
| Heavy IO | 52% | ~63°F | 98°F | 135°F | +35°F | +71°F |
| smfan | 80% | 79°F | 105°F | 136°F | +26°F | +58°F |
| smfan, FAN-0166L4 card fan | 43% | 73°F | 99°F | 127°F | +26°F | +54°F |

`smfan` goes further by following the cards themselves. Against the room it kept the optic 9°F and the chip 13°F cooler than Heavy IO, with the card fan at 80% and room to go to 100%; its run was on a day 16°F warmer, which is why its actual readings sit close to Heavy IO's. Idle, it runs the card fans of these machines at 43-79% and the CPU fans at 30-37%, with the optics at 97-104°F; under load it speeds the card fan up as far as needed.

In the SC216 a single 80 mm fan (7,000 RPM) cools every card. With all the fans at 100% its optic peaked at 111°F under load, and at 118°F on a 76°F day; Heavy IO let it reach 115°F. A faster fan there is the only way to more card cooling.

Supermicro's FAN-0166L4 (13,500 RPM, 12 V 3.0 A, hot-swap, sold for the 2U Ultra chassis) fits the 825's card-fan slot in place of the stock FAN-0126L4 (7,000 RPM, 12 V 0.6 A). In the last row of the table `smfan` held it at 43%, 7,300 RPM, and it kept the optic and the chip at least as cool against the room as the stock fan did at 80% (6,000 RPM), so it has most of its range left for a hot day. On a 76°F afternoon it ran at 49-52% (8,200-8,600 RPM), with the optic at 100°F and the chip at 127°F. Its duty-to-speed curve is steep at the bottom: 15% is 3,800 RPM, 20% 4,400, 25% 5,200, 30% 6,000, 40% 7,100. Below 30% the optic and the ConnectX chip warm up even with no traffic, so give it a 30% floor, `-m 30`. At 40% it's noticeably louder than a machine with the stock fan, but without a whine, and much quieter than the stock fan at full speed. Its full-speed current is what Supermicro rates other X10 boards' fan headers for, 3 A, so cap the card fans with `smfan`'s `-X`, e.g. `-X 85`.

For the SC216 there's Supermicro's FAN-0162L4 (13,500 RPM, 12 V 3.0 A, sold for the SC217 and SC827). It replaces the stock FAN-0126L4 in the card-fan slot, but it isn't a drop-in replacement: one of the guides that protrude from its power connector has to be trimmed off for it to fit. The same load as above, on that machine:

| SC216 card fan | fan | room | optic | chip | optic rise | chip rise |
|---|---:|---:|---:|---:|---:|---:|
| FAN-0126L4 (stock, 7,000 RPM), smfan | 100% | ~76°F | 120°F | 144°F | +44°F | +68°F |
| FAN-0162L4 (13,500 RPM), smfan | 57% | 70°F | 102°F | 115°F | +32°F | +45°F |

At 57% (9,200 RPM) the new fan kept the optic 12°F and the ConnectX chip 23°F cooler against the room than the stock fan did flat out, and the Chelsio chip read 136°F instead of 158°F. Give it the same `-X 85` cap and `-m 30` floor.

## The Chelsio T6

On one machine the Chelsio chip read the same 149°F for over half an hour, even with every fan at 100% for three and a half minutes, then dropped to 117°F after the load on the other cards ended. On another it seemed to follow the CPU fans more than the card fan. So `smfan` lets the Chelsio's temperature drive both zones; for one that runs warm whatever the fans do, start its curve higher with `-t 70 -T 90`, so it doesn't spin the fans up for nothing.

With traffic on the Chelsio's own ports as well, about 80 Gbit/s each way on the ConnectX and 90 on the Chelsio's two ports together, the Chelsio's optics ran 6-7°F warmer than the ConnectX's, so `smfan` follows the hottest optic on any card. When it watched only the ConnectX's optic, the 825 kept its card fan at the 30% floor with the Chelsio's optics at 102°F; watching all of them, it ran the fan at 39% and held them at 97-98°F. The SC216 went from 57% to 69%, and its Chelsio chip from 148°F to 138°F.

## Power

Letting idle cores sleep in C2 instead of C1 (see `etc/rc.conf.local.sample`) cut idle power, by the BMC's power reading, from 229 to about 185 W on one machine and from 190 to about 160 W on another. The cost is about 2 s of retransmits when a big transfer starts after idle, before it runs at full rate. Running powerd at full speed instead of hiadaptive made no measurable difference at idle (183 to 187 W either way, with C1).

## Model names

The BMC reports the system model stored on the board, so a board moved into another chassis keeps its old name: two of these report each other's chassis.
