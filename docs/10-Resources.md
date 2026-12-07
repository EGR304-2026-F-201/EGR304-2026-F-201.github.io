---
title: Resources
---

# Resources

## Final Fill-A-Bot Prototype

![Final Fill-A-Bot prototype with all four boards, the pump, tubing, and scale connected for testing](image/final-system.jpg)

This photograph shows the bench setup we used for the final demonstration. The main controller sent a start command to the pump board, and the pump moved water through the tubing into the cup. The scale board reported when the cup reached the selected target, and the main controller stopped the pump. The flow-sensing board monitored water movement during the fill.

[View the final system test results](index.md#requirements-and-test-results)

## Team Block Diagram

![Final Fill-A-Bot block diagram showing the connections between the four control boards](image/Block_Diagram_Final.drawio.png)

Each subsystem connects to the main controller through its own ribbon cable. The pump board receives start and stop commands, the scale board reports progress toward the target, and the flow-sensing board reports whether water is moving.

[Download the editable team block diagram](image/Block_Diagram_Final.zip)
