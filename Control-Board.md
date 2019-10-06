Control board will revolve around the STM32G431KB MCU.
In order to simplify the design of the board, I will be using the (NUCLEO-G431KB)[https://www.st.com/en/evaluation-tools/nucleo-g431kb.html] which comes in the form factor of an Arduino Nano.

# Major Hardware Used
- Microcontroller: (NUCLEO-G431KB)[https://www.st.com/en/evaluation-tools/nucleo-g431kb.html]
- IMU: (MPU6060)[https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/]
- Lifter: (LX-16A)[http://www.lewansoul.com/product/detail-17.html]
- RC receiver: (FrSky XM+)[https://www.frsky-rc.com/product/xm-plus/]
- Detecting other robots: (VL53L1X)[https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x.html]
- Detecting the ring: ???

# Software Requirements
- MCU to monitor battery voltage
  - Consider sending battery voltage to RC transmitter over telemtetry (S.Port)
- Close loop control for robot heading
- Bit-bang UART to talk to the servo
- Hardware UART for RC receiver (S.BUS)
- UAVCAN to talk to main drive ESCs
  - Consider sending ESCs status to RC transmitter over telemetry
  - Remotely acknowledge any ESC faults.