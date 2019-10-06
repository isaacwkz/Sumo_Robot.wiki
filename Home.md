# Project Log

## ESC
ESC in used is a development board from ST Microelectronics, B-G431B-ESC1.
This is a small form factor ESC based on STM32G431CBU.
It is affordable and allows the firmware to be heavily customized to any application.

### Software Used:
1. ST Motor Control Workbench (henceforth referred to as 'MCWB') is used to generate the necessary code.
2. STM32CubeIDE will be used to compile the code.
> Refer to this [errata](https://www.st.com/st-mc-suite/home/assets/pdf/release-notes/Release%20Notes%20for%20X-Cube-MCSDK.pdf) for limitations on compiling.
3. STM32CubeProgrammer was used to flash the compiled binary using the built-in ST-Link.

### Hardware Used:
1. Magnetic encoder, [AS5047P](https://ams.com/documents/20143/36005/AS5047P_DS000324_2-00.pdf), to sense the rotor position.
> A breakout board designed by [my friend](https://github.com/JustinOng/as5047breakout) was used to mount the motor as centered as possible.
2. [B-G431B-ESC1](https://www.st.com/content/ccc/resource/technical/document/user_manual/group1/86/3f/45/e0/12/18/47/85/DM00564746/files/DM00564746.pdf/jcr:content/translations/en.DM00564746.pdf)
3. NeveRest classic 40 gearbox
4. Turningy D2826/10 1400kv motor.

### ESC Configurations
Configurations changed:
1. Motor parameters (refer to the bottom of this section for an example)
2. Speed Sensing
  - Changed to Quadrature Encoder
3. Digital I/O
  - Changed quadrature encoder timer and pinout used (TIM4 and PB6/PB7 respectively)
> Refer to [datasheet](https://www.st.com/content/ccc/resource/technical/document/user_manual/group1/86/3f/45/e0/12/18/47/85/DM00564746/files/DM00564746.pdf/jcr:content/translations/en.DM00564746.pdf) for the specific pinouts.
4. Firmware Management 
  - PWM Frequency was changed to 24'000Hz
  - Current Feed Forward was turned on
  - Undervoltage sensing was changed to 14V to accomadate 4s LiPo
  - FreeRTOS was turned on
  
#### Motor Parameters: (generated from Motor Profiler)
Pole Pairs: 7

Max Speed: 10'000

Nominal Current: 30A

Nominal DC Voltage: 16.4V

Rs: 0.1R

Ls: 0.013mH

B-emf constant: 0.9V/krpm
##### Sensors:
Quadrature Sensors
Pulse per mechanical revolution: 1000
> Note that it is pulse per rev and not counts per rev

This should bring you up and running quickly.
However, some tuning is required.

[Simple explanation of Field Oriented Control Algorithm](https://www.roboteq.com/index.php/applications/100-how-to/359-field-oriented-control-foc-made-ultra-simple)
Here is a list of video produced by ST Microelectronics:

[Explanation of the implemented algorithm, parameters and API](https://www.youtube.com/watch?v=TOCgtOFq9aw&list=PLnMKNibPkDnFxzg5RExF_MNOxX6wfT95M&index=1)

[Tuning of the algorithm](https://www.youtube.com/watch?v=MiJKAMgdZ3w&list=PLnMKNibPkDnFWRMG4nOz3XDRI5-rsXCr5&index=7)

# TODO
1. Find the specific parameter that controls the torque output of the motor.
2. Decide between control over UART, CAN bus ([UAVCAN](https://uavcan.org/Specification/1._Introduction/)) or PWM.
3. Write the code to output the relative encoder position.
> this would be useful for autonomous use where the robot may be positioning itself by dead reckoning