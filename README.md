# Implementing-decentralised-automation-systems-as-communicating-state-machines-in-IEC-61499

## Elevator Control – Assignment 2 (IEC 61499)

This assignment implements an elevator control system using three main function blocks: **Btn_lock**, **CabinControl**, and **DoorControl**. Btn_lock handles button presses and ensures that only one button light is active at a time. CabinControl determines elevator movement based on requested floors and transitions between up, down, and stop states. DoorControl manages opening and closing sequences using a 3-second timer, following the lecture-style state-machine design.

All required behaviors have been completed, including button-reset logic, direction control, stopping at the closest requested floor, priority of new requests, and full door timing. Centralized and decentralized deployments were both tested, and the system performs correctly in both configurations.
