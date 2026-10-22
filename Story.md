# How TinkerSub started

It started with a necklace.

My wife dropped hers over the side as we were getting off our boat, and it went straight to the bottom. We tried everything we could think of. We lowered an endoscope camera into the water. I built waterproof housings for a PoE camera so we could look around the bottom. We went in with snorkels. We never found it.

So I started searching for a better way to see underwater, and came across [SeaPerch](https://seaperch.org), the build-it-yourself ROV kit used in schools. It looked like exactly the right place to start. Then the ideas kept growing, and I wanted to build something better.

Mounting the motors was the first real problem. Searching for a solution, I found Steve Thone's Kort nozzles on Printables. They're excellent if your bilge-pump motors are still in their plastic housings, but I'd already cut mine out, SeaPerch style. That led me to Steve's [3D-printed ROV](https://www.theneverendingprojectslist.com/rovs/3d-printed-rov), which was everything I was looking for, except that only the nozzles were available to download.

So I went quiet for a while and started designing my own, around the motors I'd already pulled out of their cases. TinkerSub began with those motors and grew from there. It's no secret that the BlueROV2 inspired it, but a BlueROV2 costs far more than I was willing to spend. I'm a software engineer, so I also wanted it run by microcontrollers and a real computer, not a box of toggle switches.

Not being able to get the print files for a design I admired is the reason this project is open source. Everything I've made is free for anyone to use, build and change:

- STL files for every printed part
- The original CAD files
- Firmware for the microcontrollers
- The software that runs on the surface computer
- A surface controller built as a Raspberry Pi cyberdeck in a Harbor Freight Apache 1800 case (coming soon)

TinkerSub isn't a $50 SeaPerch, and it isn't a $5,000 BlueROV2 either. It sits in between: a capable ROV that you can print, build, understand and make your own.

[[Home]]
