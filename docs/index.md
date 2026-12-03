---
title: Home
---
<center>
<font size="8">Fill-A-Bot: Programmable Liquid Dispenser <br>
<font size="5">Team 201<br>
**Final Report: 12/03/2026**<br>
Fall 2026<br>
<font size="4">Arizona State University<br>
**EGR 304**<br>
Professor Kevin Nichols<br>
  

</center>

## Team Introduction

Welcome to Team 201's project page. We are engineering students at Arizona State University developing Fill-A-Bot: Liquid Dispenser for EGR 304. This website documents our team organization, research, design decisions, prototype development, and testing.

Use the navigation menu to explore our work:

* [**Team Organization**](https://egr304-2026-f-201.github.io/02-Team-Organization/) — Our team charter, mission statement, and methods of collaboration.
* [**User Needs and Benchmarking**](https://egr304-2026-f-201.github.io/03-User-Needs-and%20Benchmarking/) — Our market research and analysis of customer needs.
* [**Product Requirements**](https://egr304-2026-f-201.github.io/04-Product-Requirements/) — The technical specifications and design requirements for our system.
* [**Design Ideation**](https://egr304-2026-f-201.github.io/05-design-ideation/) — Our concept generation, evaluation, and prototyping process.
* [**Team Block Diagram**](https://egr304-2026-f-201.github.io/06-team-block-diagram/) — A high-level diagram of how our system should work.
* [**Software Proposal**](https://egr304-2026-f-201.github.io/07-Software%20Proposal/) — The approach that we are taking to making Fill-A-Bot's software function.
* [**Version 2.0**](08-Version-2.md) - What we would change if we built Fill-A-Bot again.
* [**Reflection**](09-Reflection.md) - Our top 10 lessons learned and recommendations for future students.

| **Team Member** | **Individual Datasheet** |
| --- | --- |
| Nikita Bangiyev | [Nikita's Datasheet](https://nikitabang.github.io/NikitaBang_EGR304_F26.github.io/) |
| Troy Reynolds | [Troy's Datasheet](https://treyrrey480.github.io/TreyRrey.io/) |
| Clay Belsher | [Clay's Datasheet](https://ccbelshe.github.io/ccbelshe_EGR304_F26.github.io/) |
| Cole Trask | [Cole's Datasheet](https://ct-cruiser.github.io/CT-Cruiser_EGR304_F26.github.io/) |

## About Fill-A-Bot

Fill-A-Bot is a device that dispenses liquid into a user's container of choice based on inputs put in by the user. This device is for the efficiency-minded cook by providing consistent pouring of measured liquids with minimal cleanup. This system makes use of 4 microcontroller-enabled subsystem boards that ensure smooth and consistent operation. The process that has gotten us to where we are currently is extensive and has consisted of numerous brainstorm sessions, discussions regarding exact functionality, and reviews of each other's designs. This project has required us to take accountability for our own subtasks and has given us opportunities to learn in an engineering team setting. While Fill-A-Bot may not be a real product, what we've learned while developing it certainly is real.

## Final Prototype

![Fill-A-Bot final prototype with all four boards](image/final-system.jpg){ width="100%" }

All four boards connected on the lab bench for the final test. The main control board is in the center, Troy's liquid amount board and load cell are on the left, Clay's pump control board and the pump are at the top right, and Cole's flow sensing board is at the bottom. Each board has its own power adapter, and the ribbon cables carry the signals between them.

## Requirements and Test Results

This table follows our main requirements from the [Product Requirements](04-Product-Requirements.md) page to the board that handles each one, and how we tested it with all four boards connected.

| Requirement | Board that handles it | How we tested it | Result |
|---|---|---|---|
| 2.1, 3.1 Pick the amount | Main board: UP = preset 1, DOWN = preset 2, sent to Troy's board | Pressed UP and DOWN and checked that Troy's board got the preset | Pass |
| 1.2 Start and stop flow automatically | Main board tells Clay's board to run or stop the pump | Pressed START and the pump ran | Pass |
| 2.2 Monitor the amount | Troy's scale and Cole's flow sensor send their status to the main board | Watched the status change on the laptop during a fill | Pass |
| 2.3, 6.4 Stop at the target | Troy's board sends "target reached" and the main board stops the pump | Full fill with all four boards | Pass |
| 2.4 Repeat fills | Main board goes back to idle after each fill | Ran a second fill without restarting | Pass |
| 6.1 Stop at any time | STOP button on the main board | Pressed STOP in the middle of a fill | Pass |
| 2.6 No unintended dispensing | Cole's no-flow fault and the main board's cup sensor | Pinched the tube, and lifted the cup mid-fill | Pass |
| 3.3, 3.4 Show status while filling and when done | Main board prints the status to a laptop | Watched the messages during a fill | Partial: needs a laptop, no display yet (see [Version 2.0](08-Version-2.md)) |
