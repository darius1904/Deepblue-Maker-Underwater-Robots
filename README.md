# Deepblue Maker underwater robotics

STM32 firmware for underwater robot control. The included SGA demo targets the **STM32F103VC** and provides four independent PWM channels for thruster control.

> **Before connecting motors**
> The user loop starts the four-channel thruster demo automatically and repeats it after a two-second delay. Keep propulsion power disconnected while testing the firmware.

## Follow the control code

1. [Application entry point](SGA_Demo-main/Apply/Logic/Src/main.c) shows the system and user initialization sequence.
2. [User logic](SGA_Demo-main/Apply/Logic/Src/usercode.c) exposes the thruster control functions, including duty adjustment, stop, and safe mode.
3. [Thruster PWM setup](SGA_Demo-main/Doc/Thruster_PWM_Setup_Guide.md) documents the channel mapping and configuration for STM32F1 hardware.

## Build the demo

Open [STM32.uvprojx](SGA_Demo-main/Project/STM32.uvprojx) in Keil µVision with MDK-Arm. The project references the **Keil STM32F1xx Device Family Pack 2.4.0**. Select the **Demo** target, confirm the device and toolchain settings, and choose **Project → Build Target**.

The [Hardware](SGA_Demo-main/Hardware/) directory includes support for multiple STM32 families. Check the selected target against your board before flashing.

## Before powering the thrusters

Keep motor power disconnected during initial checks. Verify pin assignments, PWM frequency, and neutral pulse width against the controller specifications. Check startup and stop signals with a logic analyzer or oscilloscope before connecting propulsion hardware.
