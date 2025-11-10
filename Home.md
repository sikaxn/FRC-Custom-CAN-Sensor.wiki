Welcome to the FRC-Custom-CAN-Sensor wiki!

This guide will help you create your first FRC CAN device. 

This document is meant for roboRIO CAN 2.0 Bus running in 1Mbps. **If you are using a CANivore on roboRIO and you want your co-processor to talk to CANivore Bus, the only way to do this is to have a second CANivore connected to your co-processor. If your CTRE devices is on roboRIO bus, you could use CANAble on roboRIO bus. Using CTRE devices with Linux is out of scope of this documentation that you should refer to [CTRE presentation](https://v6.docs.ctr-electronics.com/en/stable/docs/canivore/canivore-setup.html) about it.** None of the team made custom CAN device should be connected to CANivore CAN bus. Doing so might cause malfunction and is not supported. 

It is recommended that you also check out the example code in this repository to assist your understanding. All example code are done in C++ for Arduino IDE (ESP32) and Java for roboRIO. In addition, most test script are done in Python. To use some of the script you will be needing a Python-CAN supported CAN adaptor. This documentation assumes you’re comfortable working with Arduino C++, WPILib Java on the roboRIO, and Python, and that you don’t mind looking up related API docs when needed.

## IronMaple ESP32‐FRC‐devkit sponsored by JLCPCB

If you are looking for IronMaple ESP32‐FRC‐devkit resources, please switch branch to dev-board.

Code, CAD models: https://github.com/sikaxn/FRC-Custom-CAN-Sensor/tree/dev-board/pcb

Manual: https://github.com/sikaxn/FRC-Custom-CAN-Sensor/wiki/800.-IronMaple-ESP32%E2%80%90FRC%E2%80%90devkit-Manual

Design file: https://oshwlab.com/sikaxn/seal-v2-dev-board

Factory test firmware (online flasher): https://studenttechsupport.com/customcanespfw/factory/



# Resource:

https://docs.wpilib.org/en/stable/docs/software/can-devices/can-addressing.html

https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/CAN.html

https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos.html

https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/twai.html

https://docs.reduxrobotics.com/canspec/CanandDevice
 