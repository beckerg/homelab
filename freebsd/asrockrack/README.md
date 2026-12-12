# ASRock Rack 1U4LW-B650/2L2T: cooling the 100G card

This 1U box (B650D4U-2L2T board) runs here as a 100G router with a dual-port NVIDIA ConnectX-5 Ex on its riser and two CWDM4 optics, which warn at 127°F (53°C). Its CPU is a Ryzen 9 9950X (AMD part 100-000001277), chosen for its 16 cores, one for each of the ConnectX's 16 queues. It's rated 170 W and up to 230 W of package power. That's the most ASRock Rack rates this box for (up to 170 W, judged by Cinebench R23), and far more heat than the 65 W Ryzens many of these boxes get. It has five 40×28 mm fans (Sunon VF40281BX-000U-S9H, 27,000 RPM) in a row behind the drive bays; the BMC calls them FAN1 to FAN5.

## The problem

As shipped, FAN1 to FAN4 cool the CPU, and the fan slots on the power-supply side are blanked. That leaves only FAN5 blowing into the card cage, and in ours SATA cabling partly blocked its outlet. The BMC runs every fan from the CPU temperature alone; it can't see the card. Forwarding 25 Gbit/s each way on the BMC's Optimal setting, the optics ran 50°F and 42°F above the intake air and the ConnectX chip 70°F above it. The card also hangs upside down on the riser, so its heat sinks face down.

## What we changed

- Moved FAN4 and FAN5 one slot toward the card side, so both blow into the card cage, and cleared the SATA cables out of their way.
- Ran FAN4 and FAN5 from the card's own temperatures with `arfan` (in this tree), and left FAN1 to FAN3 to the BMC.

## Results

Settled temperatures while forwarding 25 Gbit/s each way, each reading minus the BMC's `TEMP_SYS_INLET` (the intake air) at the same time:

| rise over intake (°F) | optic 1 | optic 2 | ConnectX chip |
|---|---:|---:|---:|
| as shipped, BMC Optimal (13,400 RPM) | +49.7 | +41.7 | +70 |
| FAN4/5 at 75%, original slots, small heat sinks on the optics | +43.1 | +32.9 | +76 |
| FAN4/5 at 85%, original slots | +39.7 | +32.7 | +79 |
| FAN4/5 moved into the card cage, 85% | +25.6 | +26.1 | +50.4 |
| moved, but every fan on BMC Optimal | +32.0 | +33.2 | +57.6 |

Moving the two fans cut the optics' rise by 16 to 24°F and the chip's by 20°F, far more than raising their speed had done in the original slots. The cost is about 12 to 14°F more on the CPU, which lost FAN4's share of the air and still runs well within its limits; a 65 W CPU would leave even more room. With the fans moved, the hotter optic would reach about 122°F on a 95°F day, under its 127°F warning; with the BMC running all the fans, about 128°F.

With `arfan -l 33 -L 40`, forwarding 50 to 86 Gbit/s each way, the optics hold at 94 to 97°F with FAN4 and FAN5 at 69 to 73%, on 62 to 66°F intake air.
