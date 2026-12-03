---
title: Reflection
---

## Lessons Learned

These are the 10 most important things our team learned from building Fill-A-Bot.

1. **Agree on the interface early and write it down in one place.** Our ribbon pinout and signal codes table was the most important document in the whole project. Every time a board didn't work with another board, the fix started with checking it against that table.

2. **Beep test every cable before powering up.** Clay's pump wouldn't run with the main board, and we spent a long time looking at code. A beep test showed in a few minutes that his pins 1 and 2 were swapped compared to the main board.

3. **Simple communication was the right choice for us.** We started with I2C and then UART, and switched to plain 2-wire signals on Oct 22. Every signal could be checked with a meter or an LED, which made testing each board on its own much easier.

4. **Test in stages.** We tested each board alone first, then two boards at a time, then all four. When Troy's board wasn't ready yet, we faked its signal with a jumper wire so the rest of us could keep testing.

5. **Every board needs its own power.** The ribbon doesn't carry power, so a board that isn't plugged into its adapter just shows "low target voltage" when you try to program it. Checking power first saved a lot of time later on.

6. **Small differences between boards break the whole system.** Cole's code first sent 11 for "flowing" instead of 01, which the main board reads as a sensor fault. One mismatch like that stops every fill, so each person has to check their codes against the team table.

7. **Check part values before soldering.** On the main board, the LED resistors went in as 2.2 ohm instead of 2.2k. That burned out LEDs, and later the board reset every time the yellow LED turned on.

8. **Pick parts you can actually solder.** Some of our indicator LEDs were 0805 surface-mount parts, and without the proper equipment they never got installed. Through-hole parts would have been a better choice for a hand-soldered board.

9. **Debug output saves a lot of time.** The main board prints every button, signal, and state change to a laptop. During integration, that showed exactly which board was sending the wrong thing.

10. **Water takes time to move.** The first time all the boards ran together, the main board stopped the pump because no water reached the flow sensor within 3 seconds. Priming the tubing first with Clay's manual pump button fixed it, and it taught us to think about the physical system and not just the code.

## Recommendations for Future Students

1. Practice soldering and using a multimeter (continuity, diode mode, and reading resistor color codes) before your PCB arrives, because you won't have time to learn it during the build.
2. Get comfortable with MPLAB X and XC8 early: make a project, blink an LED, read a button, and use the debugger, and know whether your project uses MCC or not.
3. Learn the basics of KiCad early, and make a team library for shared parts like the ribbon header so every board uses the same pinout.
4. Plan how your boards talk to each other first, keep it as simple as you can, and put the pinout and codes in one table that everyone follows.
5. Start testing boards together as early as possible, test in stages, and keep a simple stand-in (like a jumper wire) for any board that isn't ready yet.
