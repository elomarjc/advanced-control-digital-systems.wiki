## Contents
1. [Space Simulator](#space-simulator)
   1. [ALPHASAT](#alphasat)
   2. [AAUSAT3](#aausat3)
   3. [Orbit and Ephemeris](#orbit-and-ephemeris)
   4. [Dynamics and Kinematics](#dynamics-and-kinematics)
   5. [Disturbances](#disturbances)
   6. [Math Utilities](#math-utilities)
   7. [Sensor Emulation](#sensor-emulation)
   8. [Actuator Emulation](#actuator-emulation)
   9. [ADS](#ads)
   10. [ACS](#acs)
   11. [Other Model Utilities](#other-model-utilities)
   12. [On-Board Software](#on-board-software)

## Space Simulator
We will dive into the blocks within the `lib/aausat3_lib.slx` for simulating a satellite in its environment.

<img width="1384" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/caa93ec4-e855-44e5-a83c-99d14a2ce7c5">

For full-scale examples, visit the [Examples](https://github.com/aausat/space_simulator/wiki/Examples) page.

## ALPHASAT
Satellite system model of ALPHASAT with external forces as to control torque and disturbance torques.

<img width="280" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/1802f399-dfbd-4103-a69d-3aa15516db94">

The model needs an external force (N_ext) and a two-line element (TLE) which is a standardised format used to describe the orbit of a satellite. N_ext is found under [Actuator Emulation](#actuator-emulation) and TLE under [Orbit and Ephemeris](#orbit-and-ephemeris)

## AAUSAT3
Satellite system model of AAUSAT3.

<img width="280" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/37e6c92a-c433-4bf0-91c1-e4f15867c90d">

N_mt is found under [Actuator Emulation](#actuator-emulation) and TLE under [Orbit and Ephemeris](#orbit-and-ephemeris)

### The hierarchical structure of this block within Simulink:

<img width="1387" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/7bd64122-966d-472b-8fa7-1d5865d94371">

* **Orbit, eclipse, albedo, and magnetic field models:** Converts initial time and TLE into simulation time in Julian Date (JD). This information is used by an orbit propagator to calculate the position of the satellite in the ECI.
* **Ephemeris Models:** Uses the simulation time to calculate positions of Sun, Moon, and the rotation of the ECEF relative to ECI.
* **Spacecraft Dynamics:** Contains the satellite equations of motion derived in the full documentation linked further below.
* **Environment Disturbances:** Uses the output from the Ephemeris models and the orbit, eclipse, albedo and magnetic field models to calculate the dominating disturbances acting on the satellite. These disturbances are caused by magnetic residual, solar radiation, atmospheric drag, and the Earth's gravitational field. The Environment Disturbances block also calculates gravitational disturbances from the Sun, the Moon, and the Zonal harmonics; however, these are very small and considered negligible.

Knowing the position of the Sun, the satellite and the rotation of the Earth relative to the ECI makes it possible to calculate when the satellite is in eclipse and the Earth albedo affecting the sun sensors. It is also possible to calculate the Earth's magnetic field vector with the magnetic field model.

Refer to the full documentation for detailed equations and testing procedures: [AAUSAT3 - Attitude Determination and Control System for AAUSAT 3.pdf](https://github.com/aausat/space_simulator/files/14588647/AAUSAT3.-.Attitude.Determination.and.Control.System.for.AAUSAT.3.pdf)

## Orbit and Ephemeris
A subsystem block containing blocks pertaining to orbit, ephemeris and more!

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/24be3c2f-5d17-4c9f-950b-2fb62eed0efe">

### Inside the subsystem:
<img width="1388" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/2ca78611-8576-4f75-b795-9e9ed32c0355">

## Dynamics and Kinematics
A subsystem block containing blocks pertaining to dynamics and kinematics.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/aba691da-35f8-410f-bd00-80b561160ef3">

### Inside the subsystem:

<img width="504" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/35f947a2-e8f4-47d3-9071-06e770c32bc0">

## Disturbances
A subsystem block containing blocks pertaining to disturbances.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/1eda56ea-0e40-4ffc-af60-52c593ce0ec0">

### Inside the subsystem:

<img width="1390" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/0e6fcce6-6f08-4275-aef8-ffe5917a9251">

## Math Utilities
A subsystem block containing math operation blocks.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/e4e604b8-06eb-4d6b-b274-3828ec7d3ae0">

### Inside the subsystem:

<img width="800" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/6529be04-cfa7-45e5-a082-da7c8a9ad02a">

**Vector operations contains blocks for:**

<img width="320" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/96fb641c-5e18-4837-8ae3-312dddcb5ec6">

**Quaternion operations:**

<img width="750" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/ea1d2ec7-fb25-40b7-95ba-4a818ac893c6">

## Sensor Emulation
A subsystem block containing blocks pertaining to sensor emulation.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/0ffb11ec-35f9-43c3-862b-6e78702444e3">

### Inside the subsystem:

<img width="900" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/af4d1668-2080-4300-afe9-a4b02032929b">

## Actuator Emulation
A subsystem block containing blocks pertaining to actuator emulation.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/40da8332-d992-43e6-84f1-08a6abb0279d">

### Inside the subsystem:

<img width="750" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/11d5a293-e6c8-42bc-ac4e-d0b4354e6ee1">

## ADS
A subsystem block containing blocks pertaining to ADS.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/b7e06d5b-7788-45c1-a215-71c70e1ccc65">

### Inside the subsystem:

<img width="1380" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/c13f625a-7db1-4f64-9903-79778b209540">

## ACS
A subsystem block containing blocks pertaining to ACS.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/3ed5a2a9-faae-47dc-8f16-cdaa0d3b6a5e">

### Inside the subsystem:

<img width="500" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/4f77bf39-2696-4ddd-b782-bfb620d03018">

## Other Model Utilities 
A subsystem block containing other model utilities blocks.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/32924977-26f3-4cae-ac66-977293d03930">

### Inside the subsystem:

<img width="546" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/4c03d811-fdfe-4f48-86ce-25084b6078d0">

## On-Board Software
Software system model of Satellite.

<img width="220" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/85f7aade-4613-491b-8a83-dae7ca4f41ee">

### The hierarchical structure of this block within Simulink:

<img width="1387" alt="image" src="https://github.com/aausat/space_simulator/assets/55316370/05d1efbb-94fd-4756-bd16-31a59a6adbcd">

# :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader:

*That is all for the In-depth section. For full-scale examples, visit the [Examples](https://github.com/aausat/space_simulator/wiki/Examples) page.*
