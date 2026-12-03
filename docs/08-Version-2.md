---
title: Version 2.0
---

## Version 2.0

Our final prototype worked with all four boards connected. You pick a preset, press START, and Clay's pump runs until Troy's scale says the cup reached the target, while Cole's flow sensor and the main board's cup sensor watch for problems. The [test results](index.md#requirements-and-test-results) on our home page show what passed. Building and testing it still showed a lot of things we'd change if we made a Version 2.0. These are the biggest ones for the whole system. Each of our individual datasheets also has changes for that person's own board.

### 1. One shared ribbon pinout, printed on every board

During integration, Clay's connector had pins 1 and 2 swapped compared to the main board, so the pump command landed on the wrong pin of his PIC and the pump wouldn't run. We only found it with a beep test. In V2.0 the team would use one shared header symbol and footprint from a team KiCad library, so pin 1 is in the same spot on every board. Every board would also print the pin numbers and signal names next to its ribbon header.

### 2. Cleaner signal levels between boards

The main board's outputs go through 1N4007 diodes, so a high on the ribbon is only about 4.4V. That's barely over what a 5V PIC input needs by default, so the receiving boards had to switch their inputs to TTL levels. In V2.0 the outputs would use Schottky diodes or series resistors, so a high is close to 5V. Every input on every board would also have a pull-down, so an unplugged cable always reads 00.

### 3. A display on the main board

Right now the only way to see the status is on a laptop over the Nano's USB. That doesn't fully meet our requirements to show the selected amount and the status (3.2, 3.3, 3.4). V2.0 would put a display back on the main board, plus working status LEDs, so you can use Fill-A-Bot without a laptop.

### 4. More presets using the spare ribbon pins

We went down to 2 presets because the preset signal is only 2 wires, and the main board only uses UP and DOWN to pick between them. Ribbon pins 5-7 aren't used on any cable. Adding a third wire to the preset signal would give 8 presets without changing to a serial protocol, so the user could pick more useful amounts.

### 5. An enclosure that keeps water away from the boards

The prototype is four boards and some tubing on a bench. Our requirements say the water has to stay away from the electronics (1.5, 6.2), and our design ideation had good ideas for that, like a separate wet and dry section, a removable reservoir, and a sliding cup platform. V2.0 would put the boards in a case with the water path on its own side.

### 6. One power supply for the whole system

Every board has its own wall adapter and regulator, and the pump has its own supply too. That's a lot of adapters, and several times a board just wasn't plugged in, which showed up as a "low target voltage" error when programming. V2.0 would use one power supply with a power cable to each board. The ribbons would still carry no power, and each board would keep its own regulator. Every board would also get a power LED we could actually solder, so it's obvious when a board isn't powered.

### 7. Use the flow sensor and the scale to check each other

Right now Cole's flow sensor is only used to catch "no flow", and Troy's scale decides when to stop. If water is flowing but the weight isn't going up, something is leaking or the cup isn't under the nozzle. V2.0 would compare the two and stop the pump if they don't agree.
