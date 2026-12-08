---
title: Fill-A-Bot Software Proposal
---

## Introduction

This Fill-A-Bot prototype will make use of rudimentary two-wire four-state I/O to transfer data between the subsystems. Each subsystem will continuously monitor its respective inputs and only stop monitoring the inputs when it meets a set criteria and then outputs the necessary state. Currently, we have yet to write this program, but have a proposal in the form of a Flow Chart.

## Research Question

* Will our design have issues in regards to timing?
* How simple can we make this program?
* Will 4 states per I/O be enough to make this system work?

## Images


![Program Flow Chart](https://raw.githubusercontent.com/EGR304-2026-F-201/EGR304-2026-F-201.github.io/refs/heads/main/docs/Appendix/FillABot_Function_Flow.drawio.png){style width:"350" height:"300;"}
**Figure 1:** Our flow chart from which we will be basing our code.



## Rationale

The reason we went with this proposed system flow is because we were no longer using a serial bus protocol. We were confused by some of the instructions in the assignments that specified the use of UART. However after realizing we could use logic states put on the pins. After analyzing the various cases of use for this device, we elected that we could use two wires per "port" giving us a total of four states to work with. When divising the flow chart, we kept these features in mind. Since we were working with a four state communication line, we had to change our previous idea of the user entering an integer value and unit of the amount they wanted to merely 4 preset options. This would allow the scale board to know the amount the user selected while using such a primitive method for data transfer. 

## Results

The software was simplified to where the weight sensing board would simply send a signal when pressure was put on the load cell. This was due to the fact that the time frame was not enough to properly tune and program the circuit to accurately get weight values. However, all other aspects of the design remained unchanged. The use of the logic states for communications proved effective and robust. Once the system was working properly it was cycled multiple times and no issues were seen. 

## Conclusions and Future Work

We would like to re-implement the preset fill functionality of the system, this would be relatively easy since all that would need to be done is implement a tare function for the scale and program what raw values correspond to specific container weights. The use of logic states proved to be quite robust, however it hampered the amount of presets that could be made. Perhaps moving to a system such as SPI and I2C would be more effective in making the device more adaptable for different jobs in the household. The user could select a precise value which would be transmitted through the bus much easier. Functions could then be used to determine how much a certain volume of liquid weighs instead of using hard-coded values. 



