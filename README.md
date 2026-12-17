# Siddhesh Kavitkar

**Embedded firmware · Drone avionics · Pune, India**

I write C for STM32 flight controllers and Python to coordinate drones over MAVLink. I lead avionics and core firmware for **AARG**, our drone team at **AISSMS IOIT**.

I’m in my third year of Electronics & Telecommunication Engineering. During my research internship at **IIT Ropar**, I received the **Best Intern Award**.

### What happens when I tilt the flight controller?

I worked on the MPU6050 driver for [Marut FCU](https://github.com/siddhu561/Marut_FCU). Here’s how the ground station gets the roll and pitch angles.

1. [Read the sensor](https://github.com/siddhu561/Marut_FCU/blob/0efe92cbfab1ecc2e18091efa682f617a39e6f42/firmware/Marut_GroundFILL/Marut_GroundFILL/Core/Src/mpu6050.c#L68-L101) — The STM32 reads acceleration and angular velocity over I²C.
2. [Estimate roll and pitch](https://github.com/siddhu561/Marut_FCU/blob/0efe92cbfab1ecc2e18091efa682f617a39e6f42/firmware/Marut_GroundFILL/Marut_GroundFILL/Core/Src/mpu6050.c#L244-L264) — Kalman filters combine tilt from the accelerometer with rotation rates from the gyroscope.
3. [Send the angles](https://github.com/siddhu561/Marut_FCU/blob/0efe92cbfab1ecc2e18091efa682f617a39e6f42/firmware/Marut_GroundFILL/Marut_GroundFILL/Core/Src/mav_messages.c#L45-L58) — A MAVLink `ATTITUDE` message carries both angles to the ground station.

### Also on my bench

- [STM32F401 drivers](https://github.com/siddhu561/STM32-BareMetal-Library-STM32F401CCU6-/tree/main/Drivers) — GPIO, UART, ADC, timers, I²C and the MPU6050 in Embedded C.
- [PCB designs](https://github.com/siddhu561/SMD-PCB-Designs/tree/main/CW-142%20version_1) — The CW-142 schematic, EasyEDA layout and Gerber files.

**Open to Summer 2027 firmware internships** · [Connect on LinkedIn](https://www.linkedin.com/in/siddhesh-kavitkar-1a3469339/)
