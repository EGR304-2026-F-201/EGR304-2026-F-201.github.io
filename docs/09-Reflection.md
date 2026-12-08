---
title: Reflection
---

# Final Project Reflection

## Lessons Learned

The following ten lessons summarize our team's experience developing, assembling, programming, and integrating the Fill-A-Bot system.

1. **Establish communication requirements early.** Maintaining a shared ribbon connector pinout and command table helped each subsystem communicate correctly.

2. **Verify cable continuity before applying power.** During pump integration, troubleshooting revealed that two communication pins were swapped. Checking continuity helped identify the problem.

3. **Keep communication simple.** Moving from serial communication protocols to direct digital signals simplified programming, testing, and integration.

4. **Perform testing in stages.** Testing individual boards before connecting multiple subsystems made it easier to isolate hardware and software problems. Temporary jumper signals allowed testing to continue when another subsystem was unavailable.

5. **Verify independent power supplies.** Each board required its own power connection because the communication ribbon did not distribute power.

6. **Maintain consistent command definitions.** Incorrect digital command values caused communication errors and interrupted dispensing. Every subsystem needed to follow the same interface requirements.

7. **Verify component values before assembly.** Incorrect resistor values caused LED failures and other electrical problems during development.

8. **Consider manufacturing and assembly limitations.** Component packages should be selected based on available soldering equipment and assembly experience.

9. **Include debugging capabilities.** Monitoring communication signals and system states helped identify problems during integration.

10. **Consider the physical behavior of the system.** Water requires time to travel through the tubing. Priming the pump helped resolve initial flow-detection problems during system testing.

## Recommendations for Future Students

1. Practice soldering and multimeter measurements before receiving the manufactured PCB.

2. Become familiar with MPLAB X, XC8, GPIO configuration, and debugging early in the semester.

3. Learn KiCad and establish shared component footprints for common team connections.

4. Define subsystem communication requirements early and maintain a single reference document containing the final pin assignments and command values.

5. Begin subsystem testing and team integration as early as possible, allowing additional time for troubleshooting and unexpected hardware failures.



## Individual Reflection — Clay Belsher

### Pump Control Subsystem

My responsibility for the Fill-A-Bot project was designing, manufacturing, programming, and testing the pump control subsystem.

The original design used a MOSFET to switch the pump on and off. The design was later updated to use a DRV8871 H-bridge motor driver, allowing electrical polarity reversal while keeping the higher motor current separate from the microcontroller.

The completed PCB used a PIC18F57Q43 Curiosity Nano, an independent 9V power supply, and an L7805 voltage regulator to provide 5V to the control electronics.

### Hardware Development and Challenges

One of the biggest challenges during development was troubleshooting the power supply and microcontroller.

The original Curiosity Nano stopped functioning during hardware development and required replacement. This reinforced the importance of verifying supply voltages, checking continuity, and understanding external power configurations before connecting sensitive electronic components.

Additional challenges included fuse-holder compatibility, soldering components, and troubleshooting the debug LED circuit.

Working through these problems provided practical experience that would have been difficult to gain through simulation alone.

### Team Integration

Communication between the pump control board and the main controller was essential to the overall operation of Fill-A-Bot.

The pump control board needed to respond to digital commands from the main controller and operate the pump at the appropriate time during the dispensing process.

Testing the ribbon connector, verifying the shared ground connection, and confirming the command logic were important steps during integration.

The completed pump control subsystem successfully operated during the final team demonstration.

### Additional Recommendations

Based on my experience developing the pump control subsystem, I would recommend the following improvements for future projects:

- Verify all power supply voltages before installing the microcontroller.
- Obtain spare critical components before beginning PCB assembly.
- Confirm component dimensions and footprints before ordering.
- Include accessible test points for power and communication signals.
- Allow additional time for hardware troubleshooting.
- Maintain updated documentation whenever hardware or firmware changes are made.

### Final Outcome

The Fill-A-Bot project provided valuable hands-on experience with schematic design, PCB manufacturing, soldering, embedded programming, electrical troubleshooting, and system integration.

Although several challenges occurred throughout development, the completed pump control subsystem successfully performed its primary function within the integrated Fill-A-Bot system.

This experience reinforced the importance of communication, teamwork, careful electrical testing, and maintaining consistent documentation throughout the engineering design process.
