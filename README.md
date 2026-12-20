# Wooden Hexagon Light Panels with WLED and Hidden Buttons

![Photo of six finished wooden hexagon panels on a wall, joined in a cluster, with warm light glowing onto the wall around their edges](images/cover.jpg)

Wooden hexagon wall lights you build yourself. Six plywood hexagons carry 144 WS2812B LEDs on their backs, so the light spills onto the wall around each panel, and they look like a piece of furniture when they are off. Printed hubs and links join the panels in any shape you like. An ESP32 running WLED puts the lights on your Wi-Fi with a phone page and Home Assistant support, and four buttons hidden behind the first panel turn the lights on and off and step through your favourite presets when you press on the wood.

Remix of [DIY Wooden Nanoleaf Light Panels](https://www.instructables.com/DIY-Wooden-Nanoleaf-Light-Panels/) by Giovanni Aggiustatutto, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

There is no code to compile: the ESP32 runs WLED, installed from https://install.wled.me and set up in its web page (steps 1 and 10 below). The 7 print files (hub, link, electronics enclosure and four jigs) are in `print-files/`. The files attached to the original Instructable (print files, the author's wiring schematic `Schematic.pdf` and step photos) are in `source/upstream/`. Not yet built or run on hardware by Hawkridge.

Six plywood hexagons hang a few centimetres off the wall. Each one carries six short pieces of WS2812B LED strip on its back, 24 LEDs per panel and 144 in total, so the light spills out around the edges onto the wall. Printed hubs on the back of the panels are joined by printed links, so you can arrange the panels in any shape. The first panel holds an ESP32 running WLED, which gives you a web page on your phone, effects, presets and Home Assistant support. Four buttons hidden between that panel and its enclosure let you switch the lights and step through presets by pressing on the wood.

Everything runs from a 5 V 4 A plug-in adapter. WLED limits the LED current, so no mains wiring is involved.

### What you need

Every part is on the Bill of Material. In short: an ESP32 D1 mini board, a 5 m reel of WS2812B strip at 60 LEDs/m, a pack of 3-pin JST SM pigtail pairs (15 cm), a 5 V 4 A adapter with a 5.5 x 2.1 mm plug and a white DC extension cable, four 12 x 12 mm tactile buttons with caps, a 1000 uF capacitor, a 330 ohm resistor, 22 and 26 AWG wire, heat shrink, seven 12 x 12 in plywood sheets 8-10 mm thick, clear water-based satin varnish and 180-grit sandpaper, 62 M3 heat-set inserts, 20 M3 x 12 screws, 20 #6 x 3/4 in flat head wood screws, picture nails, white PLA, solder and cable ties.

Tools: soldering iron with a heat-set insert tip, hot glue gun, a 13 mm (1/2 in) Forstner bit in a drill press or a drill with a depth stop, a double-edge Japanese pull saw, plus two clamps, screwdrivers, pliers, a pencil and a ruler.

### 1. Install WLED on the ESP32

There is no code to write or compile. The ESP32 runs WLED, an open-source LED controller (https://github.com/wled/WLED, EUPL-1.2), and the official web installer flashes it from your browser. Do this first, before anything is soldered to the board.

1. On a computer, open https://install.wled.me in Chrome or Edge (the installer needs Web Serial, which Firefox and Safari do not have).
2. Leave the mode on Basic and pick the newest stable version (not a beta or nightly build).
3. Plug the ESP32 into the computer with a USB data cable, click Install and choose the board's serial port. If no port appears, install the USB driver for the board's USB chip (CP2104 = Silicon Labs CP210x driver; CH340 or CH9102 = WCH CH34x driver; the name is printed on the chip next to the USB socket) and try again.
4. When the install finishes, enter your Wi-Fi name and password in the installer, then click Visit Device. The WLED page opens.
5. Give the board a fixed address so you can always find it: either reserve its address in your router, or in WLED open Config > WiFi Setup and enter a static IP.

You finish the LED and button settings in step 10, once everything is wired.

### 2. Print the parts

White PLA, 0.2 mm layers, 3 walls, 20 % infill. Print the hubs and the enclosure with the flat face (the face that touches the wood) on the bed. The jigs are thin plates and print in minutes.

| File | Print | Used for |
|---|---|---|
| Hub.stl | 5 | back of panels 2 to 6 |
| Electronics enclosure.stl | 1 | back of panel 1 (ESP32 and buttons) |
| Link.stl | 5 | joins two hubs; 5 links join 6 panels in a chain or branch |
| Hexagon jig.stl | 1 | marks the hexagon outline on the plywood |
| LED jig.stl | 1 | places the LED pieces on the back of each panel |
| Center jig.stl | 1 | centres the hubs on the panels |
| Hole jig.stl | 1 | marks the four button holes on panel 1 |

A shape with a closed ring of panels, or more than six panels, needs more links and hubs: print one link per joint and one hub per extra panel.

### 3. Cut the panels

The panels are regular hexagons:

| Measure | Value |
|---|---|
| Across the flats | 170 mm (6.69 in) |
| Corner to corner | 196.3 mm (7.73 in) |
| Side length | 98.1 mm (3.86 in) |
| Inside angle at each corner | 120 degrees |
| Thickness | 8-10 mm (5/16-3/8 in) plywood |

Cut list: six panels plus one spare, each from a 200 x 175 mm blank (one blank per 12 x 12 in sheet).

1. Cut seven 200 x 175 mm blanks. Place the Hexagon jig on each blank with two flats along the long edges and trace around it with a sharp pencil.
2. The two long flats are already the blank edges (trim them to the line if the blank is oversize). The four short cuts take a triangle off each corner, at 60 degrees to the long edge. Clamp the blank to the bench with one corner overhanging, and cut just outside the traced line with the pull saw, keeping the blade upright. Then sand down to the line with 180 grit wrapped round a flat block. A closed mitre box does not work here: the blank is too wide to lie flat in it. If you have an adjustable hand mitre saw (the original build used one), set it to 30 degrees from square for straighter cuts.
3. Clamp all panels in a stack with their edges aligned and sand the sides until every panel is the same size and the corners are crisp. Then sand both faces with 180 grit.
4. Pick the nicer face of each panel as the front. Mark the back with a pencil arrow so you do not mix them up later.

### 4. Finish the panels

1. Put a small screw into the centre of the back of each panel (the hub will cover the hole later) and hang the panels on a wire so you can coat all faces and edges at once.
2. Brush on a thin coat of clear water-based satin varnish. Let it dry, sand lightly with 180 grit, and repeat for three coats in total.
3. Let the last coat cure for a day before you glue or solder anything on the back.

### 5. Cut and place the LEDs

Each panel gets six pieces of 4 LEDs, one piece along each side of the back, all running the same way round so the effects travel smoothly from panel to panel.

1. Cut the strip at the copper pads into 36 pieces of 4 LEDs (2.4 m of the 5 m reel). Keep the arrows on the strip in view: they show the data direction.
2. Tin all six pads of every piece (216 pads in total). It is slow work, but it makes the next steps much easier.
3. Lay the LED jig on the back of a panel, aligned with the edges. Peel the backing tape and press one piece into the jig along each side, with every arrow pointing the same way round the hexagon (for example clockwise when you look at the back).
4. Repeat for all six panels.

### 6. Join the LED pieces

On each panel the six pieces become one chain. Five corners get a link; the sixth corner stays open for the panel's input and output leads.

1. Pick the corner where the panel's cable will come out: the start of the first piece and the end of the last piece meet here.
2. At each of the other five corners, solder three short pieces of stripped 22 AWG solid wire: 5 V to 5 V, data out to data in, and GND to GND.
3. Before going further, test the panel: feed 5 V and GND from the adapter to the panel's 5 V and GND pads, connect the data input of the first piece through the 330 ohm resistor to GPIO 2 of the WLED board (with the board's GND joined to the panel GND), set the LED length to 24 and GPIO 2 in WLED (step 10), and check that all 24 light. Fix any piece that stays dark (usually the data joint just before it).
4. Cover every corner joint with hot glue. It stops shorts between the bare wires and holds the strip ends if the adhesive tape lets go.

### 7. Fit the hubs and the connectors (panels 2 to 6)

1. Press the M3 heat-set inserts into all 12 holes of every hub with the insert tip on your soldering iron, set a little above your PLA printing temperature. Press slowly and keep each insert square. The electronics enclosure gets 2 inserts in its two holes.
2. Find the centre of the back of each panel: draw lines between opposite corners; they cross at the centre. Use the Center jig to place the hub there, with the straight sides of the hub parallel to the sides of the panel.
3. Fix each hub with four #6 x 3/4 in flat head wood screws through its countersunk holes. Drill a 2 mm pilot hole, about 5 mm deep, first so the plywood does not split. Do not use shorter screws: the screw passes through about 13.5 mm of hub before it reaches the wood.
4. Take one 3-pin pigtail pair per panel. Use the same half of every pair as the input lead and the other half as the output lead, so the connectors of neighbouring panels always mate (each half is about 15 cm, about 30 cm between two hubs).
5. At the open corner, solder the input lead: red to 5 V, white to GND, green to the data input of the first LED piece. Solder the output lead: red to 5 V, white to GND, green to the data output of the last piece. Check your leads: if your colours differ, follow the arrow on the connector or measure with the adapter connected.
6. Cover the joints with heat shrink, lay the cables in the groove of the hub and tuck the joints into the hub's centre opening.

### 8. The first panel: buttons and ESP32

Panel 1 carries the electronics enclosure instead of a hub. Its four buttons sit between the enclosure and the wood: pressing anywhere near the centre of the panel clicks them. Buttons are wired as two pairs: one pair switches the lights on and off, the other steps through presets.

1. Place the Hole jig on the back of panel 1, aligned with the edges, and mark the four hole centres.
2. Drill four blind 13 mm holes at the marks with a Forstner bit and a depth stop. Start at about 3 mm deep. Never drill more than half the panel thickness.
3. Fit a cap on each button, put the caps into the holes and the button bodies into their spaces in the enclosure, and check the fit: the panel should sit level with its neighbours (the enclosure and the hubs sit at the same height on the wall) and each button should click when you press the wood. Deepen the holes in 0.5 mm steps until it does.
4. Solder two 26 AWG wires to each button and lead them through the holes in the enclosure. Then fix each button with hot glue to both the enclosure and the wood.
5. Lay LEDs and corner links on panel 1 as on the others (steps 5 and 6).

### 9. Wire the first panel

The ESP32 and the LEDs share the 5 V supply. Cut the male plug off the white DC extension cable; its socket end stays outside and takes the adapter plug. Identify the wire that goes to the socket's centre pin (positive) with the adapter plugged in and a meter, or from the stripe on the cable, before you solder.

| From | To | Note |
|---|---|---|
| DC cable + (centre pin) | ESP32 5V (VCC), LED 5 V pad, output lead red | one joint for all three |
| DC cable - | ESP32 GND, LED GND pad, output lead white, one wire of each button pair | common ground |
| 1000 uF capacitor | across DC cable + and - at the joint | stripe (minus) side to - |
| ESP32 GPIO 2 | 330 ohm resistor, then data in of the first LED piece | keep this wire short |
| Last LED piece data out | output lead green | goes to panel 2 |
| Buttons pair A (2 buttons) | ESP32 GPIO 27 | on and off |
| Buttons pair B (2 buttons) | ESP32 GPIO 25 | presets |

1. Wire the two buttons of each pair in parallel: one wire of each button to GND, the other wire of both buttons in pair A to GPIO 27, and of both in pair B to GPIO 25.
2. Fix the ESP32 in the enclosure with a cable tie, and the DC cable with another one at the exit you want to use (the enclosure has three, so the cable can leave in the direction that suits your shape).
3. Before plugging in the adapter, unplug the USB cable from the ESP32. Do not power the board from USB and the adapter at the same time.

### 10. Set up WLED

Plug the adapter in. The first LEDs light up in WLED's default orange. Open the WLED page at the address you set in step 1, then Config:

1. LED Preferences: LED type WS281x, length 144 (6 panels x 24; enter 24 per panel you actually connected), data GPIO 2, color order GRB.
2. In the same page, turn the brightness limiter on and set the maximum current to 2000 mA. With a 4 A adapter, never go above 3000 mA: 144 LEDs at full white would draw over 8 A.
3. Still in LED Preferences, under buttons: Button 0 on GPIO 27, type Pushbutton; Button 1 on GPIO 25, type Pushbutton. Save. Button 0 now switches the lights on and off.
4. Make the second pair step through your favourite effects. On the main page, choose an effect and colours you like and save it with + Preset as preset 1. Save more as presets 2, 3 and so on, with consecutive numbers.
5. Create one more preset, turn off Use current state, and enter this API command: {"ps":"1~3~"} (it moves to the next preset from 1 to 3 each time it runs; change the 3 to your last preset number). Save it with ID 250.
6. Config > Time & Macros, button actions: in the Button 1 row, enter 250 in the short press column. Save.

If you run Home Assistant, it discovers WLED on its own; add it under Settings > Devices.

### 11. Join and hang the panels

1. Lay the panels face down on a soft cloth in the shape you want, panel 1 at the start of the chain.
2. Put a link into the sockets of two neighbouring hubs and screw it down with four M3 x 12 screws into the inserts. One end of each link has slots: use them to even out the gap between panels cut by hand.
3. Plug the output lead of each panel into the input lead of the next, and lay the cable in the slot of the link that joins them.
4. Power up and check that all 144 LEDs light and that the effects run smoothly from panel to panel. A panel where the colours jump or run backwards has its pieces in the wrong order.
5. To hang the set, drive one picture nail into the wall for each panel, leaving the head about 4 mm out. The inside of every hub and of the enclosure has a small step that hooks over a nail head and stays hidden. Mark the nail positions by holding the joined panels against the wall, or measure them from the hub openings on the back.
6. Run the DC cable down to the adapter and plug it in.

### Troubleshooting

- WLED installer finds no port: use a USB cable that carries data, install the driver for its USB chip (step 1), or hold the BOOT button on the board while you click Install.
- Nothing lights: check the 5 V and GND joints at the power entry, the 330 ohm resistor and the GPIO 2 wire, and the LED type and GPIO in LED Preferences.
- LEDs work up to a point and stop: the data joint at the last working piece or the next connector is bad, or that piece points the wrong way. Follow the arrows.
- Random colours or flicker: check the common GND between the ESP32, the LEDs and the adapter, and that the data wire from GPIO 2 is short.
- Colours look dim with a bright white effect: that is the current limiter working. Lower the brightness or choose coloured effects instead of raising the limit.
- A button does nothing: check its GPIO in LED Preferences and that the other wire of the button goes to GND. If the panel does not press far enough, deepen its holes slightly.
- The panels cannot be found on your Wi-Fi after a router change: when WLED cannot join a network it opens its own access point, WLED-AP (default password wled1234). Connect to it with your phone and enter the new Wi-Fi details.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-wooden-hexagon-light-panels/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=wooden-hexagon-light-panels)
- [Bill of Material (PDF)](docs/Wooden%20Hexagon%20Light%20Panels%20with%20WLED%20and%20Hidden%20Buttons%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Wooden%20Hexagon%20Light%20Panels%20with%20WLED%20and%20Hidden%20Buttons%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 7 print files (STL) this build uses: Hub, Link, Electronics enclosure, Hexagon jig, LED jig, Center jig and Hole jig, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`published 2023-11-21`): the 7 STL files and the author's wiring schematic `Schematic.pdf` in `files/`, and the author's step photos in `images/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Giovanni Aggiustatutto, DIY Wooden Nanoleaf Light Panels - https://www.instructables.com/DIY-Wooden-Nanoleaf-Light-Panels/ (Instructable `published 2023-11-21`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, wiring schematic and photos were published by Giovanni Aggiustatutto under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. The ESP32 runs WLED (https://github.com/wled/WLED, EUPL-1.2, by Christian Schwinne and the WLED contributors), installed from its official web installer; WLED is linked, not included in this repository.

Changes in this repository: a Bill of Material with US-available parts and every screw size on its own row, LED leads changed to ready-made 15 cm 3-pin pigtail pairs, wood screws lengthened to #6 x 3/4 in after measuring the hub, a 1000 uF capacitor and a 330 ohm data resistor added per the WLED wiring advice, a cut list for the panels, the WLED set-up rewritten for the current web installer, and a rewritten build guide. Print files unchanged.
