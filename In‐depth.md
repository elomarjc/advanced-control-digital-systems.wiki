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
We will dive into the blocks within the [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for simulating a satellite in its environment.

[[/images/aausat3_lib_overview.png|AAUSAT3 Space Simulator Library]]

For full-scale examples, visit the [Examples](Examples) page.

## ALPHASAT
Satellite system model of ALPHASAT with external forces as to control torque and disturbance torques.

[[/images/sat.jpg|ALPHASAT System Model]]

The model needs an external force (N_ext) and a two-line element (TLE) which is a standardised format used to describe the orbit of a satellite. N_ext is found under [Actuator Emulation](#actuator-emulation) and TLE under [Orbit and Ephemeris](#orbit-and-ephemeris)

## AAUSAT3
Satellite system model of AAUSAT3.

[[/images/aausat3_lib_block.png|AAUSAT3 Satellite System Block]]

N_mt is found under [Actuator Emulation](#actuator-emulation) and TLE under [Orbit and Ephemeris](#orbit-and-ephemeris)

### The hierarchical structure of this block within Simulink:

> **Simulink Model:** Open the AAUSAT3 block in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) to inspect the complete subsystem architecture.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/7bd64122-966d-472b-8fa7-1d5865d94371`

* **Orbit, eclipse, albedo, and magnetic field models:** Converts initial time and TLE into simulation time in Julian Date (JD). This information is used by an orbit propagator to calculate the position of the satellite in the ECI.
* **Ephemeris Models:** Uses the simulation time to calculate positions of Sun, Moon, and the rotation of the ECEF relative to ECI.
* **Spacecraft Dynamics:** Contains the satellite equations of motion derived in the full documentation linked further below.
* **Environment Disturbances:** Uses the output from the Ephemeris models and the orbit, eclipse, albedo and magnetic field models to calculate the dominating disturbances acting on the satellite. These disturbances are caused by magnetic residual, solar radiation, atmospheric drag, and the Earth's gravitational field. The Environment Disturbances block also calculates gravitational disturbances from the Sun, the Moon, and the Zonal harmonics; however, these are very small and considered negligible.

Knowing the position of the Sun, the satellite and the rotation of the Earth relative to the ECI makes it possible to calculate when the satellite is in eclipse and the Earth albedo affecting the sun sensors. It is also possible to calculate the Earth's magnetic field vector with the magnetic field model.

Refer to the full documentation for detailed equations and testing procedures: [AAUSAT3 - Attitude Determination and Control System for AAUSAT 3.pdf](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/Literature/Satellites/AAUSAT3/AAUSAT3%20-%20Attitude%20Determination%20and%20Control%20System%20for%20AAUSAT%203.pdf)

## Orbit and Ephemeris
A subsystem block containing blocks pertaining to orbit, ephemeris and more!

[[/images/orbit.png|Orbit and Ephemeris]]

### Inside the subsystem:
> **Subsystem Location:** Open the `Orbit and Ephemeris` subsystem inside [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for TLE propagation and ephemeris blocks.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/2ca78611-8576-4f75-b795-9e9ed32c0355`

## Dynamics and Kinematics
A subsystem block containing blocks pertaining to dynamics and kinematics.

[[/images/dynamic.jpg|Dynamics and Kinematics]]

### Inside the subsystem:
> **Subsystem Location:** Open the `Dynamics and Kinematics` subsystem in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for satellite Euler/quaternion equations of motion.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/35f947a2-e8f4-47d3-9071-06e770c32bc0`

## Disturbances
A subsystem block containing blocks pertaining to disturbances.

[[/images/noise.jpg|Disturbances]]

### Inside the subsystem:

[[/images/disturbances_subsystem.png|Disturbances Subsystem Overview]]

The disturbances subsystem models:
* **Magnetic Residual:** Interaction between the spacecraft magnetic residual dipole and Earth's geomagnetic field.
* **Solar Radiation Pressure (SRP):** Photon momentum transfer exerting torques on the satellite body surfaces.
* **Aerodynamic Drag:** Upper atmospheric particle interactions dominant in Low Earth Orbit (LEO).
* **Gravity Gradient:** Differential gravitational pull across non-spherical mass distributions.

## Math Utilities
A subsystem block containing math operation blocks.

[[/images/math.jpg|Math Utilities]]

### Inside the subsystem:

[[/images/matrix.jpg|Matrix Operations]]

**Vector operations contains blocks for:**
- Vector norm, cross product, and dot product
- Direction cosine matrix (DCM) conversion

> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/96fb641c-5e18-4837-8ae3-312dddcb5ec6`

**Quaternion operations:**
- Quaternion multiplication and normalization
- Quaternion to rotation matrix / Euler angles conversion

> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/ea1d2ec7-fb25-40b7-95ba-4a818ac893c6`

## Sensor Emulation
A subsystem block containing blocks pertaining to sensor emulation.

[[/images/magnetometer.jpg|Sensor Emulation]]

### Inside the subsystem:
> **Subsystem Location:** Open `Sensor Emulation` in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for 3-axis magnetometer, sun sensor, and gyro noise models.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/af4d1668-2080-4300-afe9-a4b02032929b`

## Actuator Emulation
A subsystem block containing blocks pertaining to actuator emulation.

[[/images/magnetorquer.jpg|Actuator Emulation]]

### Inside the subsystem:
> **Subsystem Location:** Open `Actuator Emulation` in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for magnetorquer coils and reaction wheel dynamics.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/11d5a293-e6c8-42bc-ac4e-d0b4354e6ee1`

## ADS
A subsystem block containing blocks pertaining to ADS (Attitude Determination System).

[[/images/Kalman.jpg|ADS (Attitude Determination System)]]

### Inside the subsystem:
> **Subsystem Location:** Open `ADS` in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for TRIAD, MEKF, and sensor fusion filters.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/c13f625a-7db1-4f64-9903-79778b209540`

## ACS
A subsystem block containing blocks pertaining to ACS (Attitude Control System).

[[/images/control.jpg|ACS (Attitude Control System)]]

### Inside the subsystem:
> **Subsystem Location:** Open `ACS` in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for B-dot detumbling, slide-mode (SM), and LQR attitude controllers.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/4f77bf39-2696-4ddd-b782-bfb620d03018`

## Other Model Utilities 
A subsystem block containing other model utilities blocks.

[[/images/blackboard.jpg|Other Model Utilities]]

### Inside the subsystem:
> **Subsystem Location:** Open `Other Model Utilities` in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for simulation rate pacing and logging helpers.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/4c03d811-fdfe-4f48-86ce-25084b6078d0`

## On-Board Software
Software system model of Satellite.

[[/images/sat.jpg|On-Board Software]]

### The hierarchical structure of this block within Simulink:
> **Subsystem Location:** Open `On-Board Software` in [`lib/aausat3_lib.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/lib/aausat3_lib.slx) for flight software logic, mode management, and telemetry formatting.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/05d1efbb-94fd-4756-bd16-31a59a6adbcd`

# :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader: :space_invader:

*That is all for the In-depth section. For full-scale examples, visit the [Examples](Examples) page.*
