<html><head></head><body><h1>TinkerSub Wiki</h1>
<p><strong>TinkerSub KB-1</strong> is a printable, open-source ROV you can build and change: a 3D-printed PETG frame, PVC hulls, HDPE side plates, six oil-filled thrusters made from 1200 GPH bilge-pump motors, and a Raspberry Pi Zero 2 W + Pico control stack, flown from a laptop over a Cat6 tether.</p>
<p><a href="https://raw.githubusercontent.com/bgreig/TinkerSub/main/Images/Renders/front.png">TinkerSub KB-1</a></p>
<p>This wiki is for everything around the build that doesn't belong in the guide: where to buy the hard-to-find parts, build tips, problems people hit and how they fixed them, and changes people have made.</p>
<h2>Start here</h2>

  |  
-- | --
Build guide | TinkerSub_KB-1_Assembly_Guide.pdf: ordering, printing, cutting, building, wiring, testing and the first dive
Print files | TinkerSub_KB-1_Core.3mf and TinkerSub_KB-1_Frame.3mf (Bambu Studio, plates laid out), or the STLs in STL/
Shopping list | BOM_hardware.csv
CAD | Part STEP files in CAD/STEP/parts; the full assembly is in Releases
Firmware | Firmware/: Pico, Pi bridge, topside program
Questions and problems | Issues


<h2>Build order</h2>
<ol>
<li>Order parts (motors, dome, LEDs and drivers take longest)</li>
<li>Print the parts and press in the heat-set inserts (chart in guide Appendix B)</li>
<li>Cut the two side plates from one 24 x 24 in HDPE sheet (templates in guide Appendix A)</li>
<li>Build the thrusters, electronics sled, hull, battery pod and lights</li>
<li>Assemble the frame: stations, side plates and thrusters, belly pan, junction box, wiring, cowl</li>
<li>Test: vacuum and dunk tests, bench power-up, pool trim, then dives in stages</li>
</ol>
<h2>Build notes and tips</h2>
<p>Things that aren't obvious from the guide, collected while building KB-1:</p>
<ul>
<li><strong>Cree XHP50.2:</strong> buy the bare LED on a <strong>20 mm copper (DTP) star, 6 V version</strong>. Searches for "XHP50.2" mostly return flashlights. The 12 V version will not run from the 3S pack. 5000 K or 6500 K are both fine.</li>
<li><strong>Light window:</strong> <strong>flat</strong> glass, <strong>28 mm diameter x 3 mm thick</strong> (27.8-28.1 mm). Not 28.5 mm, not domed, not a focusing lens. Flashlight-parts sellers (AliExpress, KaiDomain) list them by diameter.</li>
<li><strong>Light heat-sink disc:</strong> 6061 aluminium, <strong>42 mm x 5 mm</strong>, no larger than 42.5 mm or the head won't fit the cowl sleeve. Easiest: have them laser-cut with the holes (e.g. SendCutSend, 0.187 in 6061).</li>
<li><strong>Station nut pockets (603/604/605):</strong> the hex pockets are a tight fit for M4 nuts. Thread the nut onto a bolt, warm it with the soldering iron and press it in flush.</li>
<li><strong>Hull flange face holes (201/203):</strong> the six 2.5 mm holes are M3 tap-drill size on purpose (no room for inserts). Tap them M3, or let the M3 x 16 screws cut their own thread slowly.</li>
<li><strong>Lifting:</strong> carry it by the lower corner windows of the side plates, never by the cowl, a thruster or the dome.</li>
</ul>
<h2>Pages</h2>
<ul>
<li>[[Parts sourcing]]: where builders found each hard-to-find part, with links</li>
<li>[[Build log]]: photos and notes from builds</li>
<li>[[Troubleshooting]]: problems and fixes</li>
<li>[[Modifications]]: changes people have made and tested</li>
<li>[[Changelog]]: what changed in the files, and when</li>
</ul>
<h2>Safety</h2>
<p>The battery is a home-built lithium-ion pack: build it with the BMS and fuses as the guide shows, never charge it wet, and charge it where a fire would do no harm. Leak-test every sealed enclosure empty before electronics or the battery go in. Keep the 12 V wiring separate from the 3.3 V logic.</p>
<h2>Contributing</h2>
<p>Built one, found a better part, fixed a problem? Add it to the wiki, or open an <a href="https://github.com/bgreig/TinkerSub/issues">issue</a> or a pull request. Photos help.</p>
<h2>License</h2>
<p>Hardware: CERN-OHL-S-2.0 · Software: MIT · Documentation: CC BY-SA 4.0</p></body></html># TinkerSub Wiki

**TinkerSub KB-1** is a printable, open-source ROV you can build and change: a 3D-printed PETG frame, PVC hulls, HDPE side plates, six oil-filled thrusters made from 1200 GPH bilge-pump motors, and a Raspberry Pi Zero 2 W + Pico control stack, flown from a laptop over a Cat6 tether.

![[TinkerSub KB-1](https://raw.githubusercontent.com/bgreig/TinkerSub/main/Images/Renders/front.png)](https://raw.githubusercontent.com/bgreig/TinkerSub/main/Images/Renders/front.png)

This wiki is for everything around the build that doesn't belong in the guide: where to buy the hard-to-find parts, build tips, problems people hit and how they fixed them, and changes people have made.

## Start here

| | |
|---|---|
| **Build guide** | [[TinkerSub_KB-1_Assembly_Guide.pdf](https://github.com/bgreig/TinkerSub/blob/main/TinkerSub_KB-1_Assembly_Guide.pdf)](https://github.com/bgreig/TinkerSub/blob/main/TinkerSub_KB-1_Assembly_Guide.pdf): ordering, printing, cutting, building, wiring, testing and the first dive |
| **Print files** | `TinkerSub_KB-1_Core.3mf` and `TinkerSub_KB-1_Frame.3mf` (Bambu Studio, plates laid out), or the STLs in [`[STL/](https://github.com/bgreig/TinkerSub/tree/main/STL)`](https://github.com/bgreig/TinkerSub/tree/main/STL) |
| **Shopping list** | [`[BOM_hardware.csv](https://github.com/bgreig/TinkerSub/blob/main/BOM_hardware.csv)`](https://github.com/bgreig/TinkerSub/blob/main/BOM_hardware.csv) |
| **CAD** | Part STEP files in [`[CAD/STEP/parts](https://github.com/bgreig/TinkerSub/tree/main/CAD/STEP/parts)`](https://github.com/bgreig/TinkerSub/tree/main/CAD/STEP/parts); the full assembly is in [[Releases](https://github.com/bgreig/TinkerSub/releases)](https://github.com/bgreig/TinkerSub/releases) |
| **Firmware** | [`[Firmware/](https://github.com/bgreig/TinkerSub/tree/main/Firmware)`](https://github.com/bgreig/TinkerSub/tree/main/Firmware): Pico, Pi bridge, topside program |
| **Questions and problems** | [[Issues](https://github.com/bgreig/TinkerSub/issues)](https://github.com/bgreig/TinkerSub/issues) |

## At a glance

| | |
|---|---|
| Size | 351 W x 328 H x 508 L mm (13.8 x 12.9 x 20.0 in) |
| Weight | About 12.5 kg in air before foam and ballast |
| Thrusters | 6 x 1200 GPH bilge-pump motors, oil-filled: 4 vectored at 45 deg, 2 vertical |
| Power | 3S8P 18650 pack, 11.1-12.6 V |
| Camera | Arducam on a pan-tilt (+/-90 deg pan, +/-45 deg tilt) behind a 100 mm acrylic dome |
| Lights | 2 x Cree XHP50.2 (6 V), aimed 15 deg down |
| Printing | 92 parts, about 2.5 kg black + 1.1 kg yellow PETG, Bambu Lab A1 (256 mm bed) |
| Parts cost | Roughly US$1,100-1,300 |
| Target depth | 60 ft (18 m), not yet tested |

## Build order

1. Order parts (motors, dome, LEDs and drivers take longest)
2. Print the parts and press in the heat-set inserts (chart in guide Appendix B)
3. Cut the two side plates from one 24 x 24 in HDPE sheet (templates in guide Appendix A)
4. Build the thrusters, electronics sled, hull, battery pod and lights
5. Assemble the frame: stations, side plates and thrusters, belly pan, junction box, wiring, cowl
6. Test: vacuum and dunk tests, bench power-up, pool trim, then dives in stages

## Build notes and tips

Things that aren't obvious from the guide, collected while building KB-1:

- **Cree XHP50.2:** buy the bare LED on a **20 mm copper (DTP) star, 6 V version**. Searches for "XHP50.2" mostly return flashlights. The 12 V version will not run from the 3S pack. 5000 K or 6500 K are both fine.
- **Light window:** **flat** glass, **28 mm diameter x 3 mm thick** (27.8-28.1 mm). Not 28.5 mm, not domed, not a focusing lens. Flashlight-parts sellers (AliExpress, KaiDomain) list them by diameter.
- **Light heat-sink disc:** 6061 aluminium, **42 mm x 5 mm**, no larger than 42.5 mm or the head won't fit the cowl sleeve. Easiest: have them laser-cut with the holes (e.g. SendCutSend, 0.187 in 6061).
- **Station nut pockets (603/604/605):** the hex pockets are a tight fit for M4 nuts. Thread the nut onto a bolt, warm it with the soldering iron and press it in flush.
- **Hull flange face holes (201/203):** the six 2.5 mm holes are M3 tap-drill size on purpose (no room for inserts). Tap them M3, or let the M3 x 16 screws cut their own thread slowly.
- **Lifting:** carry it by the lower corner windows of the side plates, never by the cowl, a thruster or the dome.

## Pages

- [[Parts sourcing]]: where builders found each hard-to-find part, with links
- [[Build log]]: photos and notes from builds
- [[Troubleshooting]]: problems and fixes
- [[Modifications]]: changes people have made and tested
- [[Changelog]]: what changed in the files, and when

## Safety

The battery is a home-built lithium-ion pack: build it with the BMS and fuses as the guide shows, never charge it wet, and charge it where a fire would do no harm. Leak-test every sealed enclosure empty before electronics or the battery go in. Keep the 12 V wiring separate from the 3.3 V logic.

## Contributing

Built one, found a better part, fixed a problem? Add it to the wiki, or open an [[issue](https://github.com/bgreig/TinkerSub/issues)](https://github.com/bgreig/TinkerSub/issues) or a pull request. Photos help.

## License

Hardware: CERN-OHL-S-2.0 · Software: MIT · Documentation: CC BY-SA 4.0