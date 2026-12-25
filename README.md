# homelab

FreeBSD scripts for servers with fast NICs: interrupt affinity for the NICs, fan control driven by the NICs' own temperatures, holding the CPU at its lowest speed while the UPS runs on battery, and powering a machine off once it has sat idle. They're laid out by machine type, each in the FreeBSD directory structure it installs into:

- `freebsd/common` works on any machine.
- `freebsd/asrockrack` is for ASRock Rack boards with an AST2600 BMC.
- `freebsd/supermicro-x10` is for Supermicro X10 boards.

To install, copy `common` and your machine type into place, then enable the services you want in rc.conf. For example, on a Supermicro X10 machine:

    cp -R freebsd/common/ /
    cp -R freebsd/supermicro-x10/ /

Each machine type also has the `loader.conf.local`, `rc.conf.local` and `sysctl.conf.local` its machines run, as `.sample` files so copying the tree doesn't overwrite your own. They hold the boot, hardware and tuning settings that go with these scripts, with each machine's interfaces, addresses and services left out; the comments explain why each setting is there.

## Interrupt affinity

These rc.d scripts bind a NIC's interrupt threads one per core, and only on the cores of the CPU (NUMA domain) to which the NIC is attached. They originated from the BSD Router Project's scripts (https://github.com/ocochard/BSDRP). Each takes `<name>_enable` and `<name>_dryrun` (print what it would do instead of doing it); the Mellanox and Chelsio ones also take `<name>_avoidncpu` (leave that many cores at the start of the domain alone).

- `mellanox_affinity`: mce(4) ports. One completion channel per core, the three control vectors on the first core. With `mellanox_affinity_channels="auto"` (the default) it first cuts a port's channels to the domain's core count; `"keep"` wraps the extra channels onto the same cores.
- `chelsio_affinity`: cxgbe(4) T5/T6. Spreads the queues of all the card's ports over the domain's cores, one per core, and puts the error and event vectors on its first core. It suggests a `hw.cxgbe.nrxq` when a port's queue count doesn't match the domain's core count.
- `ixl_affinity`: ixl(4). iflib already binds each queue to its own core in the NIC's domain, so on its own this re-binds the same cores; it only matters if iflib's choice ends up outside that domain.
- `ix_affinity`: ix(4).

## Fan control

The BMCs on these boards run the fans from the CPU and board sensors; they can't see the temperatures of the NICs' chips and optical modules. The two daemons below, arfan and smfan, read them (the optical modules on any card through ifconfig, the ConnectX chips through mce(4), the Chelsio chip through cxgbe(4)) and set the fans through the BMC with ipmitool (sysutils/ipmitool). Each runs under daemon(8) from its rc.d script, logs its changes to syslog, and lists its options with `-h`. Each saves the BMC's own fan settings when it starts and puts them back when it stops, unless the intake air is 77°F (25°C) or warmer; then it leaves the fans at 100%, as the safer choice.

- `arfan` (asrockrack): runs the fans given with `-f` (FAN4 and FAN5 by default) from the hottest ConnectX module and chip, and leaves the other fans to the BMC. Tested on a B650D4U-2L2T (BMC 9.05). `freebsd/asrockrack/README.md` tells how moving two fans fixed that box's card cooling.
- `smfan` (supermicro-x10): puts the BMC in Full mode and runs both fan zones: the card zone (FANA, FANB) from the modules and the ConnectX and Chelsio chips, the CPU zone (FAN1-6) from the CPUs and the Chelsio chip. Tested on X10DRi and X10DRi-T boards (BMC 3.91). `freebsd/supermicro-x10/README.md` compares the BMC's fan modes for the cards.

## UPS power cap

`powercap` (common) holds the CPU at its lowest speed while the UPS runs on battery, so a busy machine draws less and the battery lasts longer, and lets powerd run as usual when mains power is back. NUT's upsmon runs it from its notify script on the ONBATT and ONLINE events, through sudo: `usr/local/etc/nut/notify.sh.sample` is such a notify script, and `usr/local/etc/sudoers.d/nut-powercap.sample` the sudoers rule, which lets the nut user run powercap and nothing else, with no arguments. powercap reads the UPS status itself (upsc) and restarts powerd through its rc.d script, in min mode on battery and as rc.conf has it on mains. Its options go in `powercap_flags` in rc.conf, and `-h` lists them.

## Power off when idle

`idleoff` (common) powers a machine off once it has been idle for an hour: no login session used (typed in) for that hour, the 5-minute load average under 0.5, and no interface moving 10 Mbit/s or more in or out. A login left open but untouched, on a serial console or over ssh, doesn't keep it up, nor do commands run over ssh without a terminal. Five minutes before it powers off it warns everyone logged in, with wall(1), and tells them again if the machine gets busy and won't power off after all. It runs under daemon(8) from its rc.d script (`idleoff_enable`), logs to syslog, and its options (the hour, the load, the rate, the warning, and `-n` for a dry run) go in `idleoff_flags`, e.g. `idleoff_flags="-m 120 -w 10"`; `-h` lists them. `service idleoff stop` keeps a machine up until `service idleoff start` or the next boot, and each start counts the idle hour from zero.

## Console cables

`doc/digi-console-cables.md` has the pinouts of two Digi cables for the RJ-45 serial ports of a Digi PortServer TS: 76000631, to a Cisco-style RJ-45 console port (switches), and 76000697, to a PC's DB-9 serial port; enough to make them yourself.

## Pinned tab rows in Firefox

`doc/firefox-sidebery-pinned-rows.md` shows how to split the pinned tabs of the Sidebery extension into independent rows, so adding or removing a pinned tab moves only the tabs in its own row: a pinned placeholder tab as a row break, a short CSS rule in Sidebery's styles editor, and one hidden Sidebery setting; and how to hide Firefox's own tab bar, so Sidebery is the only tab list.
