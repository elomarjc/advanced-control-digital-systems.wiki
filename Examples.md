## Contents
1. [ALPHASAT - LQR With Reaction Wheels](#alphasat---lqr-with-reaction-wheels)
    1. [Plots](#plots)
    2. [3D Animation](#3d-animation)
2. [ALPHASAT - SM With Reaction Wheels](#alphasat---sm-with-reaction-wheels)
    1. [Sliding Mode Control](#sliding-mode-control)
    2. [Plots](#plots-1)
3. [GOMX3 - SM With Reaction Wheels](#gomx3---sm-with-reaction-wheels)
4. [LQR Test](#lqr-test)
5. [LQR Alphasat](#lqr-alphasat)
6. [ADS](#ads)
    1. [ADS Test](#ads-test)
    2. [ADS Test Plot](#ads-test-plot)
    3. [ADS Test Simulation](#ads-test-simulation)
7. [Albedo Eclipse](#albedo-eclipse)
    1. [Albedo Test](#albedo-test)
    2. [Albedo Plot](#albedo-plot)
    3. [Albedo Irradiance Plot](#albedo-irradiance-plot)
    4. [Eclipse Test](#eclipse-test)
    5. [Eclipse Plot](#eclipse-plot)
    6. [TOMS Plot](#toms-plot)
8. [Animation](#animation)
9. [B-dot](#b-dot)
    1. [B-dot Filter](#b-dot-filter)
    2. [B-dot Simulation](#b-dot-simulation)
    3. [B-dot Test](#b-dot-test)
10. [Disturbance](#disturbance)
    1. [Disturbance Test](#disturbance-test)
    2. [Disturbance Plot](#disturbance-plot)
11. [IGRF](#igrf)
    1. [IGRF Test](#igrf-test)
    2. [IGRF Magnitude Plot on IGRF Map](#igrf-magnitude-plot-on-igrf-map)
12. [SatBall](#satball)
    1. [SatBall Testbed](#satball-testbed)
    2. [Attitude Estimation Data Processing](#attitude-estimation-data-processing)
    3. [EKF Data Plot](#ekf-data-plot)
    4. [EKF Simulation](#ekf-simulation)
    5. [ROS test](#ros-test)

Simulink model files with specific controllers for evaluating individual controllers.

[[/images/test_folder_overview.png|Test Directory Overview]]

## ALPHASAT - LQR With Reaction Wheels

Nadir and Targeting Pointing using LQR

Open up: `test/sm_control/lqr_control_alphasat.slx`

[[/images/lqr_control_alphasat_model.png|ALPHASAT LQR Control with Reaction Wheels]]

> **Simulink Model:** [`test/sm_control/lqr_control_alphasat.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/sm_control/lqr_control_alphasat.slx)

You can open blocks by left clicking them (or in some cases opening in new tab).

#### Plots
To visualize simulation data through graphs:

> **Scope Block:** Open the scope blocks in the model to visualize attitude state vectors and pointing errors.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/133aee37-42b2-41e7-9d95-f77c02337270`

- Left-click on the scope to open up graphs and analyze the results.

> **Scope Results:** Displays attitude quaternion, angular velocity error, and control torque trajectories converging to nadir pointing.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/bc3864b0-3179-4155-a444-a9211feac6f8`

#### 3D Animation
Ensure you have installed the add-on 'Simulink 3D Animation' for 3D visualizations. Follow these steps:

1. Open the 3D Animation interface:

[[/images/simulink_3d_animation_interface.png|Simulink 3D Animation Interface]]

2. Left-click on the Earth block to initiate the 3D animation:

[[/images/Earth.jpg|Earth 3D Block]]

3. Visualize the 3D animation of the satellite pointing at a red dot on Earth:

[[/images/satellite_pointing_3d_earth.png|Satellite Pointing at Red Target on Earth]]

## ALPHASAT - SM With Reaction Wheels

Nadir pointing using Slide Mode Control (SM)

Open up: `test/sm_control/sm_control_alphasat.slx`

> **Simulink Model:** [`test/sm_control/sm_control_alphasat.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/sm_control/sm_control_alphasat.slx)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/e4fa5514-7405-4ff0-ad83-cd63f9649620`

#### Sliding Mode Control

> **Sliding Mode Controller:** Double-click the SMC subsystem block to inspect the sliding manifold and switching function.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/84c0f43c-d330-4fea-b889-06dda3522752`

#### Plots

> **Scope Results:** Displays sliding surface dynamics, boundary layer chattering attenuation, and angular velocity damping.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/b5431810-62c0-47e1-995e-869dae6814a7`

## GOMX3 - SM With Reaction Wheels
Open up: `test/sm_control/gomx3_control`

> **Simulink Model:** [`test/sm_control/gomx3_control.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/sm_control/gomx3_control.slx)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/43fb7a78-caf5-4f75-b64d-797fb5ea83fb`

It does not run thus documentation is not available [As per 7. march, 2024].

## LQR Test

Open: `test/sm_control/lqr_test.slx`

Step response on LQR test.

> **Simulink Model:** [`test/sm_control/lqr_test.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/sm_control/lqr_test.slx)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/f0a6fe02-f382-40dd-8530-204b32303b77`

#### Results

> **Step Response Results:** Scope output demonstrating closed-loop response of the linearized state feedback system.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/981786ad-89b6-4661-a420-2b7afdb70761`

## LQR Alphasat

Open: `test/sm_control/lqr_alphasat.m`

The MATLAB script models a control system for an alphasat mechanism using LQR (Linear Quadratic Regulator) control. It involves modeling the motor dynamics, reference frames, and control strategies to regulate the mechanism's angular velocity.

<details>
<summary>MATLAB Code</summary>

```matlab

clc                 % Clear command window
clear all           % Clear all variables from workspace
close all           % Close all figures

Ts = 1;             % Sampling time
Ts_motor = 1/4;     % Motor sampling time
alpha = deg2rad(60);    % Angle in radians
beta = deg2rad(19.47);  % Angle in radians

% Transformation matrix from wheel to tetrahedron
P_w_th = [cos(beta)    -cos(beta)*cos(alpha)  -cos(beta)*cos(alpha)    0;
          0            cos(beta)*cos(alpha/2) -cos(beta)*cos(alpha/2)  0;
          -sin(beta)   -sin(beta)             -sin(beta)               1];

P_th_w = P_w_th'*(P_w_th*P_w_th')^-1;   % Inverse transformation matrix

% Moment of inertia matrix
Jb = [6.714e2 -9.903e-1 7.125e-1;
    -9.903e-1 7.044e2 9.894e-1;
    7.125e-1 9.894e-1 7.267e2] * 1.0e-6;

[R_s_c,Js] = eig(Jb);  % Eigenvalues and eigenvectors

Jsx = Js(1,1);  % Eigenvalue along x-axis
Jsy = Js(2,2);  % Eigenvalue along y-axis
Jsz = Js(3,3);  % Eigenvalue along z-axis

%% Motor Specifications
Kt = 1.81e-3;   % Motor torque constant
Ke = 1.81e-3;   % Motor back EMF constant

Rmo = 4.44;     % Motor resistance
bm = 6.3895e-08;    % Motor viscous damping coefficient

Lambda_m = (Kt*Ke/Rmo + bm);    % Motor damping coefficient
Gamma_m = (Kt/Rmo);             % Motor torque constant
Jm = 0.3811e-6;                  % Motor inertia

%% Reference frames
q_s_c = A2q(R_s_c);             % Convert rotation matrix to quaternion
q_s_tetra = [0 0 1 0]';         % Quaternion for tetrahedron frame
q_th_c = qmult(qinv(q_s_tetra),q_s_c);   % Quaternion for tetrahedron to wheel frame
R_th_c = quat2rotm([q_th_c(4) q_th_c(1) q_th_c(2) q_th_c(3)])'; % Rotation matrix

Wb_o = [0 -0.0012 0]';  % Angular velocity vector in the body frame
Wc_o = qRot(Wb_o,q_s_c);   % Angular velocity vector in the wheel frame

%% Motor model
Am = -Jm^-1 * Lambda_m; % Motor state matrix
Bm = Jm^-1 * Gamma_m;   % Motor input matrix
Cm = 1;                 % Motor output matrix
Dm = 0;                 % Motor feedthrough matrix

ss_motor = ss(Am,Bm,Cm,Dm); % State-space representation of motor model
[b,a] = ss2tf(Am,Bm,Cm,Dm); % Convert state-space model to transfer function
tf_motor = tf(b,a);         % Transfer function of motor
D_motor = c2d(tf_motor,Ts_motor,'Tustin');    % Discretize motor transfer function
c = pid(0.0018,0.004);      % Define PID controller
cl = feedback(c*tf_motor,1);    % Closed-loop transfer function
d_cl = c2d(cl,Ts_motor,'zoh');  % Discretize closed-loop transfer function

[y,t] = step(d_cl*1000,5);     % Step response of closed-loop system

% Plot motor response
figure
stairs(t,y)
hold on 
plot([0 5],[1000 1000],'--')
grid on
title('Motor PI Regulator')
xlabel('Time [s]')
ylabel('Angular velocity [rad/s]')
legend('Motor speed','Speed Reference');
ylim([0 1500]);

pole_motor_of_cl = pole(cl)   % Calculate poles of closed-loop system

%% Calculation for Angular Acceleration
Aws = -Js^-1 * (skew_matrix(Js*Wc_o) - skew_matrix(Wc_o)*Js);   % Angular acceleration matrix
Aq = 0.5*skew_matrix(Wb_o);    % Quaternion derivative matrix

A = [Aq 0.5*eye(3);
    zeros(3)  Aws];    % System matrix

B = [zeros(3);-Js^-1];  % Input matrix
C = eye(6);             % Output matrix
D = zeros(6,3);         % Feedthrough matrix

ss_alpha = ss(A,B,C,D); % State-space representation for angular acceleration
D_alpha = c2d(ss_alpha,Ts,'Tustin');    % Discretize state-space system
rank_of_ss_alpha = rank(ctrb(ss_alpha))    % Rank of controllability matrix

%% LQR Controller Design
Q = [ones(1,3)*deg2rad(0.5)^-2 ones(1,3)*deg2rad(1)^-2];   % State error weights
Q = diag(Q);
R = (eye(3)*(3e-6)^(-2));   % Control input weights
[K_lqr,S,e] = dlqr(D_alpha.a,D_alpha.b,Q,R);   % LQR controller gain

save('lqr_gain.mat','K_lqr');  % Save LQR gain

alpha_cl = ss_alpha.a-ss_alpha.b*K_lqr;    % Closed-loop system matrix

sys_cl = ss(alpha_cl,ss_alpha.b,ss_alpha.c,ss_alpha.d); % Closed-loop state-space system
pole_sys = abs(pole(sys_cl))         % Magnitude of poles of closed-loop system
pole_motor_of_abs_cl = abs(pole(cl)) % Magnitude of poles of closed-loop motor system

```
</details>

#### Usage

1. Open the MATLAB script in MATLAB.
2. Run the script to execute the modeling and analysis procedures.

#### Results

> **Results:** Motor angular velocity response curves generated by running [`test/sm_control/lqr_alphasat.m`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/sm_control/lqr_alphasat.m).
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/61bd0bc7-b085-48d6-b9d8-42dd929dfcae` og `https://github.com/aausat/space_simulator/assets/55316370/92addbda-0a66-45b7-bdcc-ce910d1c21de`



- Motor speed response plot: Demonstrates the motor speed response over time, compared to the speed reference.
- Pole locations of the closed-loop motor system: Indicates the poles of the closed-loop motor system, providing insights into stability.
- Pole locations of the overall system: Displays the poles of the overall control system, essential for assessing system behavior and stability.

### Plot Control Data

Open: `test/sm_control/plot_control_data.m`

The MATLAB script generates plots for control data, including satellite attitude, angle error, control voltage, and angular velocity of reaction wheels. The plots provide insights into the performance and behavior of the control system.

<details>
<summary>MATLAB Code</summary>

```matlab

clc             % Clear command window
close all       % Close all figures

plot_time = [280 310];  % Time range for plotting
omega_lim = 1600;       % Limit for angular velocity
u_lim = 3.3;            % Limit for voltage
q_e_lim = [-90,90];     % Limit for quaternion
figure_width = '\figurewidth';  % Figure width for LaTeX
figure_height = '5cm';  % Figure height for LaTeX

reduce_factor = 10;     % Factor for data reduction
LONG_DATA = 0;          % Flag for long data

if LONG_DATA
    for i = 1:4
        q_i_s(:,i) = -1.*decimate(sim_q_s.Data(:,i),reduce_factor,2);   % Decimate satellite attitude quaternion
        q_i_ref(:,i) = decimate(sim_q_ref.Data(:,i),reduce_factor,2);     % Decimate reference quaternion
    end
    q_i_s(:,5) = decimate(sim_q_s.Time,reduce_factor,2);   % Decimate time
    q_i_ref(:,5) = decimate(sim_q_ref.Time,reduce_factor,2); % Decimate time
    
    % Plot attitude quaternions
    figure;
    plot(q_i_s(:,5),q_i_s(:,1),q_i_s(:,5),q_i_s(:,2),q_i_s(:,5),q_i_s(:,3),...
        q_i_s(:,5),q_i_s(:,4));
    hold on
    plot(q_i_ref(:,5),q_i_ref(:,1),'k--',q_i_ref(:,5),q_i_ref(:,2),'k--',...
        q_i_ref(:,5),q_i_ref(:,3),'k--',q_i_ref(:,5),q_i_ref(:,4),'k--');
    xlim([200 800]);
    title('')
    ylabel('Quaternion [-]');
    xlabel('Time [s]');
    legend('q_{1}','q_{2}','q_{3}','q_{4}');
    grid on
    grid minor
    matlab2tikz('fig/attitude_long.tex',...
        'height',figure_height,...
        'width',figure_width)
else
    q_i_s = sim_q_s;
    q_i_ref = sim_q_ref;
    
    % Plot attitude quaternions
    figure;
    plot(-1*q_i_s);
    hold on
    p_ref = plot(q_i_ref,'k--');
    xlim(plot_time);
    title('')
    ylabel('Quaternion [-]');
    xlabel('Time [s]');
    legend('q_{1}','q_{2}','q_{3}','q_{4}');
    grid on
    grid minor
    matlab2tikz('fig/attitude.tex','height',figure_height,'width',figure_width)
end

euler = sim_euler_e;    % Euler angle error
u_rw = sim_u_rw;        % Reaction wheel voltage
omega_rw = sim_omega_rw;    % Reaction wheel angular velocity

% Plot Euler angle error
figure;
p_e = plot(euler);
hold on
plot(plot_time,[5 5],'k--',plot_time,[-5 -5],'k--')
xlim(plot_time);
ylim(q_e_lim);
title('')
ylabel('Angle Error [deg]');
xlabel('Time [s]');
legend('Roll','Pitch','Yaw');
grid on
grid minor
matlab2tikz('fig/euler_error.tex','height',figure_height,'width',figure_width)

% Plot reaction wheel voltage
figure;
p_u = plot(u_rw);
xlim(plot_time);
ylim([0,u_lim]);
title('')
ylabel('Voltage [V]');
xlabel('Time [s]');
legend('RW1','RW2','RW3','RW4');
grid on
grid minor
matlab2tikz('fig/control.tex','height',figure_height,'width',figure_width)

% Plot reaction wheel angular velocity
figure;
p_omega = plot(omega_rw);
xlim(plot_time);
ylim([0,omega_lim]);
title('')
ylabel('Angular velocity [rad/s]');
xlabel('Time [s]');
legend('RW1','RW2','RW3','RW4');
grid on
grid minor
matlab2tikz('fig/motor_vel.tex','height',figure_height,'width',figure_width)

```
</details>

#### Usage

1. Open the MATLAB script in MATLAB.
2. Modify parameters such as `plot_time`, `omega_lim`, `u_lim`, and `q_e_lim` as needed.
3. Run the script to generate the plots.

#### Results

- **Satellite Attitude Plot**: Shows the quaternion components representing satellite attitude over time. The dashed lines represent the reference quaternion values.
- **Angle Error Plot**: Displays the roll, pitch, and yaw angle errors over time. Threshold lines indicate acceptable error bounds.
- **Control Voltage Plot**: Illustrates the control voltages applied to the reaction wheels over time.
- **Motor Velocity Plot**: Shows the angular velocities of the reaction wheels over time.

## ADS

### ADS Test
Open: `test/ads/ads_test.mdl`

> **Simulink Model:** [`test/ads/ads_test.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/ads/ads_test.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/35515c22-bb0d-4c73-a8e6-b93715f87132`

It DOES NOT run, due to missing variable `sim_par` thus documentation is not available [As per 15. march, 2024].

### ADS Test Plot

Open: `test/ads/ads_test_plot.m`

This MATLAB script is used to plot ADS (Attitude Determination System) test data. It visualizes various parameters related to real and estimated attitude, angular velocity, residuals, errors, and algorithm execution times.

#### Usage

```matlab
ads_test_plot(test_name, check_data, varargin)
```

##### Input Parameters

- `test_name`: Name of the test data file to be loaded.
- `check_data`: A flag (0 or 1) indicating whether to plot the raw data for verification.
- `varargin`: Additional optional parameters.
  - `'plotname'`: Specify this option to save the generated plot with a custom name.

#### Data Structure

The script expects the input data to have the following structure:

| Slot       | Description                     | Unit   |
|------------|---------------------------------|--------|
| 1          | Time                            | [s]    |
| 2:4        | Real attitude                   | [deg]  |
| 5:7        | Real angular velocity           | [deg/s]|
| 8:10       | Estimated attitude UKF          | [deg]  |
| 11:13      | Estimated angular velocity UKF  | [deg/s]|
| 14:16      | Sun vector residual             | [-]    |
| 17:19      | Magnetic field vector residual  | [-]    |
| 20:22      | Angular velocity residual       | [deg/s]|
| 23:25      | Error in attitude               | [deg]  |
| 26:28      | Error in angular velocity       | [deg/s]|
| 29:31      | Estimated attitude UKF          | [deg]  |
| 32:34      | Estimated angular velocity UKF  | [deg/s]|
| 35:37      | Bias magnetometer               | [nT]   |
| 38:40      | Bias gyros                      | [deg/s]|
| 41:43      | Sun vector residual             | [-]    |
| 44:46      | Magnetic field vector residual  | [-]    |
| 47:49      | Angular velocity residual       | [deg/s]|
| 50:52      | Error in attitude               | [deg]  |
| 53:55      | Error in angular velocity       | [deg/s]|
| 56:58      | Estimated attitude SVD          | [deg]  |
| 59:61      | Error in attitude for SVD       | [deg]  |
| 62         | Sum of covariance matrix (SVD)  | [-]    |
| 63         | Algorithm execution time (UKF)   | [s]    |
| 64         | Algorithm execution time (Bias)  | [s]    |
| 65         | Algorithm execution time (SVD)   | -      |
| 66:68      | Environment disturbances        | [Nm]   |
| 69:71      | Permanent magnet disturbance    | [Nm]   |
| 72:74      | Control torque                  | [Nm]   |
| 75         | Eclipse (Real)                  | [-]    |
| 76         | Eclipse (Software)              | [-]    |

#### Example

```matlab
ads_test_plot('ukf_test_data.mat', 1, 'plotname', 'my_custom_plot')
```

This example loads the data from 'ukf_test_data.mat', plots the raw data for verification, and saves the plot as 'my_custom_plot.pdf'

#### Additional Notes

- Eclipse periods in the plots are indicated for reference.
- Execution times for various algorithms are displayed.
- Disturbance torque, permanent magnet disturbance torque, and control torque are visualized.

### ADS Test Simulation

This MATLAB script, `ads_test_sim.m`, is designed for the automated testing of the Attitude Determination and Control System (ADS). It utilizes a simulation data structure and sensor data structure to simulate various conditions and evaluate the performance of the ADS under different scenarios.

#### Usage
Run the simulation.

#### Simulation Data Structure

The simulation data structure contains information about the satellite's physical properties, initial conditions, and simulation parameters.

| Slot | Description            | Unit |
|------|------------------------|------|
| 1:3  | Center of Mass         | [m]  |
| 4    | Mass of Satellite      | [kg] |
| 5:7  | Inertia                | [kg*m] |
| 8:11 | Q_S_C (quaternion)     | [-]  |
| 12:15| Initial Attitude       | [-]  |
| 16:18| Initial Angular Velocity| [rad/s] |
| 19   | Initial JD (Real)      | [JD] |
| 20   | Initial JD (SW)        | [JD] |
| 21   | Sample Frequencies (data)| [Hz] |
| 22   | Sample Frequencies (SW)| [Hz] |
| 23   | Sample Frequencies (filters)| [Hz] |
| 24   | Enable Permanent Magnet | [-] |
| 25:26| SVD Observation Weights| [-]  |
| 27   | Magnetic Dipole Moment | [A*m^2] |

#### Sensor Data Structure

The sensor data structure defines the characteristics of magnetometer, sunsensor, and gyroscope sensors.

##### Magnetometer

| Slot | Description                    | Default Value | Unit |
|------|--------------------------------|---------------|------|
| 1    | Sampling Frequency             | 1             | [Hz] |
| 2    | Noise (standard deviation)     | 3             | [deg]|
| 3:5  | Bias (x,y,z)                   | (2000,4000,0) | [nT] |
| 6    | Placement error (heading)      | 1             | [deg]|
| 7    | Placement error (tilt)         | 1             | [deg]|

##### Sunsensor

| Slot | Description                    | Default Value | Unit |
|------|--------------------------------|---------------|------|
| 8    | Sampling Frequency             | 1             | [Hz] |
| 9    | Noise (standard deviation)     | 3.33          | [deg]|
| 10:11| Bias (theta, phi)              | (0,0)         | [deg]|
| 12   | Number of Samples (unused)     | 1             | [-]  |

##### Gyroscope

| Slot | Description                    | Default Value | Unit |
|------|--------------------------------|---------------|------|
| 13   | Sampling Frequency             | 1             | [Hz] |
| 14   | Noise (standard deviation)     | 0.2           | [deg]|
| 15:17| Bias (x,y,z)                   | (-0.2,-0.2,-0.2)| [deg/s]|
| 18   | Placement error (heading)      | 1             | [deg]|
| 19   | Placement error (tilt)         | 1             | [deg]|


#### Default Values

The script provides default values for sensor_data, simulation time, initial Julian dates, satellite parameters, sampling frequencies, enabling permanent magnet, magnetic dipole moment, and SVD weights.

#### Test Cases

The script includes multiple predefined test cases, each representing different conditions and scenarios to evaluate the ADS performance. Users can choose a specific test case by modifying the `sim_access` variable to 1 for the desired case. Here are the available test cases:

| Test Case | Scenario                               |
|-----------|--------------------------------------------------------|
| 1         | Perfect Conditions - No biases or disturbances         | 
| 2         | Realistic Bias in Magnetometer                         |
| 3         | Realistic Bias in Gyroscope                            |
| 4         | Realistic Biases Magnetometer and Gyroscope.           |
| 5         | Large Bias in Magnetometer                             |
| 6         | Large Bias in Gyroscope                                |
| 7         | Large Bias in both Magnetometer and Gyroscope    |
| 8         | Realistic Inertia Displacement                         |
| 9         | Unrealistic Inertia Displacement                       |
| 10        | Sensor Displacement                                    |

#### Results and Plots

The script generates simulation results, including data, sensor parameters, and simulation parameters, and saves them in MATLAB `.mat` files for further analysis. It also produces various plots to visualize the ADS performance under different test scenarios.

#### Additional Notes

- The script includes detailed comments to guide users on modifying input parameters or adding new test scenarios.
- Simulation results are stored in the specified directory (`test/ads/`) and can be further analyzed or visualized as needed.

## Albedo Eclipse

### Albedo Test

Open up:`test/albedo_eclipse/albedo_test.mdl`

> **Simulink Model:** [`test/albedo_eclipse/albedo_test.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/albedo_eclipse/albedo_test.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/940839bf-e901-41d7-b1a2-6a419451d192`

It DOES RUN, but I don't really know what it is doing [As per 15. march, 2024].

### Albedo Plot
This code generates a series of contour plots representing reflectivity matrices, calculates total irradiance for each position, simulates an orbit, and visualizes it along with labels and a map from Orbitron.

Run:`test/albedo_eclipse/albedo_test_plot.m`, this will take 10 min to finish.

[[/images/albedo-plot.png|Albedo Test Irradiance Plot]]

Partially WORKS [As per 19. march, 2024].

### Albedo Irradiance Plot

Run:`test/albedo_eclipse/albedo_irradiance_plot.m`

It DOES NOT RUN, it loops forever [As per 19. march, 2024].

### Eclipse Test

Open up:`test/albedo_eclipse/eclipse_test.mdl`

> **Simulink Model:** [`test/albedo_eclipse/eclipse_test.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/albedo_eclipse/eclipse_test.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/44a9e696-dd88-4d2e-8e7c-8c7498177723`

It DOES RUN, but I don't really know what it is doing [As per 15. march, 2024].

### Eclipse Plot
This code simulates an orbit, plots maps showing the satellite trajectory with indication of eclipses, and calculates the duration of eclipses in hours.

Run:`test/albedo_eclipse/albedo_test_plot.m`, this will take 10 min to finish.

[[/images/eclipse_map.jpg|Eclipse Map Plot]]

### TOMS Plot
Run:`test/albedo_eclipse/toms_plot.m`.

This code loads TOMS reflectivity data for 2005 and generates a surface plot with a grayscale colormap, displaying the reflectivity values across the specified x and y-axis cells.

<details>
<summary>MATLAB Code</summary>

```matlab
%% TOMS Reflectivity Data Plot for 2005
close all;              % Close all figures
clear;                  % Clear workspace variables
clc;                    % Clear command window

load ga050101-051231.mat   % Load TOMS reflectivity data for the year 2005
surface(data,'EdgeColor','none')   % Plot the surface data with no edges
colormap gray           % Set colormap to grayscale
colorbar                % Display colorbar
xlim([1 288]);          % Set limit for x-axis
ylim([1 180]);          % Set limit for y-axis
fontsize = 12;          % Define font size for labels
xlabel('X-axis cells [-]', 'FontSize', fontsize)   % Add label for x-axis
ylabel('Y-axis cells [-]', 'FontSize', fontsize)   % Add label for y-axis

```
</details>

#### Results
> **Albedo Results:** Irradiance values computed using the TOMS albedo data across the satellite orbit.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/5eb64796-211c-4f6f-823f-b467307bfb7b`

## Animation
Open up: `test/animation/animation_test.mdl`

> **Simulink Model:** [`test/animation/animation_test.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/animation/animation_test.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/d13988cd-dbec-48de-946f-7a0dea931a7c`

Running the Simulink results in:

[[/images/orbit.png|Satellite Orbit VRML Animation]]

## B-dot

### B-dot Filter
Open up: `test/b_dot/B_dot_filter.mdl`

> **Simulink Model:** [`test/b_dot/B_dot_filter.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/b_dot/B_dot_filter.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/139159a5-9758-406d-83f8-0222509af920`

And left clicking the scope `bdot_cont` in the following plot:

> **Scope Output:** Filtered time-derivative estimate $\mathbf{\dot{B}}$ from magnetometer input.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/34f205f3-0104-4b3f-bfc7-8ff68ca7eb71`

### B-dot Simulation
Open up: `test/b_dot/B_dot_sim.mdl`

> **Simulink Model:** [`test/b_dot/B_dot_sim.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/b_dot/B_dot_sim.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/3f7461d7-2a4d-4686-be77-8d4b0dd83dde`

Does NOT run, due to missing variable `w_c`, `temp_coil` and `angular_vel` [As per 21. march, 2024].

### B-dot Test
Open up: `test/b_dot/b_dot_test.m`

This MATLAB script is used for B-dot simulations and power calculations under different conditions. It simulates the behavior of a satellite's B-dot control system and analyzes power consumption.

<details>
<summary>MATLAB Code</summary>

```matlab
clear
close all
clc

Simulate=0; % Run simulations 1=true,0=false
Plot_sim=1; % Make plots 1=true,0=false
Extra_stuff=0; % Calculate extra stuff 1=true,0=false

save_dir='test/b_dot/';

%% Angular difference between nadir vector and B-field vector over Aalborg
if Extra_stuff==1
    % B-field vector over aalborg
    % http://www.ngdc.noaa.gov/geomagmodels/struts/calcIGRFWMM
    V_b=[12998.5,45.3,36231.7];
    V_b_norm=V_b/norm(V_b);
    
    % Nadir vector
    V_n=[0,0,1];
    
    % Angle in degree
    angle_z_B_aalborg=180/pi*acos(V_b_norm*V_n')
end

%% Bodeplots of filter
if Extra_stuff==1
    s=tf('s');
    wc=0.7;
    H=wc*s/(s+wc);
    figure
    bode(H)
    G=c2d(H,0.1);
    figure
    bode(G)
    
    s=tf('s');
    wc=0.7*10000;
    H=wc*s/(s+wc);
    figure
    bode(H)
    G=c2d(H,0.1);
    figure
    bode(G)
end

%% Filter simulations (angular_vel=10)
if Extra_stuff==1
    % variables
    sim_duration=200;
    angular_vel=10;
    temp_coil=85;

    sim('b_dot_filter', sim_duration);
    
    fig_size=[12,18]; % cm
    figure('PaperUnits', 'centimeters','PaperPosition', [0.0,(29.2-fig_size(1)) fig_size(2) fig_size(1)]); %210 � 297 A4
    set(gcf,'DefaultAxesFontSize',8,'DefaultAxesFontName', 'Times New Roman');
    set(gcf,'DefaultAxesColorOrder',[0,0,0;0.6,0.6,0.6],'DefaultAxesLineStyleOrder','-|--');
    
    subplot(2,2,1)
    plot(sim_time,bdot_c_matlab)
    ylabel('Continous B-dot (dx/dt simulink blok) [T/s]')
    legend('Bdot_x','Bdot_y','Bdot_z')
    axis([0 sim_duration -8*10^(-6) 8*10^(-6)]);
    grid;
    
    subplot(2,2,2)
    plot(sim_time,bdot_c_filter)
    ylabel('Continous B-dot (filter) [T/s]')
    legend('Bdot_x','Bdot_y','Bdot_z')
    axis([0 sim_duration -8*10^(-6) 8*10^(-6)]);
    grid;
    
    subplot(2,2,3)
    h=get(gca,'Position');
    set(gca,'Position',[h(1) h(2)+0.04 h(3) h(4)])
    time_disc=[0:0.1:sim_duration];
    plot(time_disc,bdot_d_nofilter)
    ylabel('Discrete B-dot (no filter) [T/s]')
    xlabel('Time [s]')
    legend('Bdot_x','Bdot_y','Bdot_z')
    axis([0 sim_duration -8*10^(-5) 8*10^(-5)]);
    grid;
    
    subplot(2,2,4)
    h=get(gca,'Position');
    set(gca,'Position',[h(1) h(2)+0.04 h(3) h(4)])
    plot(time_disc,bdot_d_filter)
    ylabel('Discrete B-dot (filter) [T/s]')
    xlabel('Time [s]')
    legend('Bdot_x','Bdot_y','Bdot_z')
    axis([0 sim_duration -8*10^(-6) 8*10^(-6)]);
    grid; 
    print('-dpdf','bdot_filter_sim')
end

%% B-dot simulation (temp_coil=85,angular_vel=10)
if Simulate==1
    fprintf('B-dot simulation 1 \n');

    % variables
    sim_duration=4*5830;
    angular_vel=10;
    temp_coil=85;
    w_c=0.7;
    
    sim('b_dot_sim', sim_duration); 
    
    save([save_dir,'b_dot_temp85_omega10_data','.mat'],'temp_coil','angular_vel','sim_duration','w_c','omega_s','power_mt','angle_z_B');
end

%% B-dot simulation (temp_coil=30,angular_vel=10)
if Simulate==1
    fprintf('B-dot simulation 2 \n');

    % variables
    sim_duration=4*5830;
    angular_vel=10;
    temp_coil=30;
    w_c=0.7;
    
    sim('b_dot_sim', sim_duration); 
    
    save([save_dir,'b_dot_temp30_omega10_data','.mat'],'temp_coil','angular_vel','sim_duration','w_c','omega_s','power_mt','angle_z_B');
end

%% B-dot simulation (temp_coil=-25,angular_vel=10)
if Simulate==1
    fprintf('B-dot simulation 3 \n');

    % variables
    sim_duration=4*5830;
    angular_vel=10;
    temp_coil=-25;
    w_c=0.7;
    
    sim('b_dot_sim', sim_duration); 
    
    save([save_dir,'b_dot_tempm25_omega10_data','.mat'],'temp_coil','angular_vel','sim_duration','w_c','omega_s','power_mt','angle_z_B');
end

%% B-dot simulation (temp_coil=30,angular_vel=500)
if Simulate==1
    fprintf('B-dot simulation 4 \n');
    
    % variables
    sim_duration=8*5830;
    angular_vel=500;
    temp_coil=30;
    w_c=0.7*10000;
    
    sim('b_dot_sim', sim_duration); 
    
    save([save_dir,'b_dot_temp30_omega500_data','.mat'],'temp_coil','angular_vel','sim_duration','w_c','omega_s','power_mt','angle_z_B');
end

%% Plot figures
if Plot_sim==1
    clear
    Dutycycle=0.88;
    Ts_bdot=0.1;
    
    load b_dot_temp85_omega10_data
    
    % Detumble time in [orbits]
    for i=1:sim_duration
        if omega_s(i,1)>0.3 || omega_s(i,1)<-0.3 || omega_s(i,2)>0.3 || omega_s(i,2)<-0.3 || omega_s(i,3)>0.3 || omega_s(i,3)<-0.3
            detumble_time_sim1=i;
        end
    end
    detumble_time_sim1=detumble_time_sim1/5830
    
    % power calc in [W]
    Time_start=0;
    Time_end=5830;
    Avrg_Power_per_axis_sim1_orbit1=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim1_orbit1=sum(Avrg_Power_per_axis_sim1_orbit1)+6*0.005*Dutycycle
    Time_start=5830;
    Time_end=2*5830;
    Avrg_Power_per_axis_sim1_orbit2=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim1_orbit2=sum(Avrg_Power_per_axis_sim1_orbit2)+6*0.005*Dutycycle
    Time_start=2*5830;
    Time_end=3*5830;
    Avrg_Power_per_axis_sim1_orbit3=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim1_orbit3=sum(Avrg_Power_per_axis_sim1_orbit3)+6*0.005*Dutycycle
    Time_start=3*5830;
    Time_end=4*5830;
    Avrg_Power_per_axis_sim1_orbit4=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim1_orbit4=sum(Avrg_Power_per_axis_sim1_orbit4)+6*0.005*Dutycycle
    
    load b_dot_temp30_omega10_data
    
    % Detumble time in [orbits]
    for i=1:sim_duration
        if omega_s(i,1)>0.3 || omega_s(i,1)<-0.3 || omega_s(i,2)>0.3 || omega_s(i,2)<-0.3 || omega_s(i,3)>0.3 || omega_s(i,3)<-0.3
            detumble_time_sim2=i;
        end
    end
    detumble_time_sim2=detumble_time_sim2/5830
    
    fig_size=[18,18]; % cm
    figure('PaperUnits', 'centimeters','PaperPosition', [0.0,(29.2-fig_size(1)) fig_size(2) fig_size(1)]); %210 � 297 A4
    set(gcf,'DefaultAxesFontSize',8,'DefaultAxesFontName', 'Times New Roman');
    set(gcf,'DefaultAxesColorOrder',[0,0,0;0.6,0.6,0.6],'DefaultAxesLineStyleOrder','-|--');
    subplot(3,1,1)
    time_plot=0:((sim_duration/5830)/sim_duration):(sim_duration/5830);
    plot(time_plot,omega_s)
    set(gca,'ytick',(-15:5:15))
    ylabel('Angular Velocity [deg/s]')
    legend('^s\omega_x','^s\omega_y','^s\omega_z','Location','SouthEast')
    axis([0 sim_duration/5830 -15 15]);
    grid;
    subplot(3,1,2)
    h=get(gca,'Position');
    set(gca,'Position',[h(1) h(2)+0.04 h(3) h(4)])
    time_plot2=2:((sim_duration/5830)/sim_duration):3;
    plot(time_plot2,omega_s(2*5830:3*5830,:))
    set(gca,'ytick',(-0.3:0.1:0.3))
    ylabel('Angular Velocity [deg/s]')
    legend('^s\omega_x','^s\omega_y','^s\omega_z','Location','SouthEast')
    axis([2 3 -0.3 0.3]);
    grid;
    subplot(3,1,3)
    h=get(gca,'Position');
    set(gca,'Position',[h(1) h(2)+0.08 h(3) h(4)])
    plot(time_plot,angle_z_B)
    set(gca,'ytick',(0:30:180))
    ylabel('Angle [deg]')
    xlabel('Time [orbits]')
    axis([0 sim_duration/5830 0 180]);
    legend('Angular deviation between SBRF z-axis and B-field vector','Location','SouthEast')
    grid;
    print('-dpdf','bdot_plot1')
    
    % power calc in [W]
    Time_start=0;
    Time_end=5830;
    Avrg_Power_per_axis_sim2_orbit1=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim2_orbit1=sum(Avrg_Power_per_axis_sim2_orbit1)+6*0.005*Dutycycle
    Time_start=5830;
    Time_end=2*5830;
    Avrg_Power_per_axis_sim2_orbit2=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim2_orbit2=sum(Avrg_Power_per_axis_sim2_orbit2)+6*0.005*Dutycycle
    Time_start=2*5830;
    Time_end=3*5830;
    Avrg_Power_per_axis_sim2_orbit3=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim2_orbit3=sum(Avrg_Power_per_axis_sim2_orbit3)+6*0.005*Dutycycle
    Time_start=3*5830;
    Time_end=4*5830;
    Avrg_Power_per_axis_sim2_orbit4=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim2_orbit4=sum(Avrg_Power_per_axis_sim2_orbit4)+6*0.005*Dutycycle
    
    load b_dot_tempm25_omega10_data
    
    % Detumble time in [orbits]
    for i=1:sim_duration
        if omega_s(i,1)>0.3 || omega_s(i,1)<-0.3 || omega_s(i,2)>0.3 || omega_s(i,2)<-0.3 || omega_s(i,3)>0.3 || omega_s(i,3)<-0.3
            detumble_time_sim3=i;
        end
    end
    detumble_time_sim3=detumble_time_sim3/5830
    
    % power calc in [W]
    Time_start=0;
    Time_end=5830;
    Avrg_Power_per_axis_sim3_orbit1=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim3_orbit1=sum(Avrg_Power_per_axis_sim3_orbit1)+6*0.005*Dutycycle
    Time_start=5830;
    Time_end=2*5830;
    Avrg_Power_per_axis_sim3_orbit2=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim3_orbit2=sum(Avrg_Power_per_axis_sim3_orbit2)+6*0.005*Dutycycle
    Time_start=2*5830;
    Time_end=3*5830;
    Avrg_Power_per_axis_sim3_orbit3=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim3_orbit3=sum(Avrg_Power_per_axis_sim3_orbit3)+6*0.005*Dutycycle
    Time_start=3*5830;
    Time_end=4*5830;
    Avrg_Power_per_axis_sim3_orbit4=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim3_orbit4=sum(Avrg_Power_per_axis_sim3_orbit4)+6*0.005*Dutycycle
    
    load b_dot_temp30_omega500_data
    
    % Detumble time in [orbits]
    for i=1:sim_duration
        if omega_s(i,1)>0.3 || omega_s(i,1)<-0.3 || omega_s(i,2)>0.3 || omega_s(i,2)<-0.3 || omega_s(i,3)>0.3 || omega_s(i,3)<-0.3
            detumble_time_sim4=i;
        end
    end
    detumble_time_sim4=detumble_time_sim4/5830
    
    fig_size=[6,18]; % cm
    figure('PaperUnits', 'centimeters','PaperPosition', [0.0,(29.2-fig_size(1)) fig_size(2) fig_size(1)]); %210 � 297 A4
    set(gcf,'DefaultAxesFontSize',8,'DefaultAxesFontName', 'Times New Roman');
    set(gcf,'DefaultAxesColorOrder',[0,0,0;0.6,0.6,0.6],'DefaultAxesLineStyleOrder','-|--');
    time_plot=0:((sim_duration/5830)/sim_duration):(sim_duration/5830);
    plot(time_plot,omega_s)
    set(gca,'ytick',(-800:200:800))
    ylabel('Angular Velocity [deg/s]')
    xlabel('Time [orbits]')
    legend('^s\omega_x','^s\omega_y','^s\omega_z','Location','SouthEast')
    axis([0 sim_duration/5830 -800 800]);
    grid;
    print('-dpdf','bdot_plot2')

    % power calc in [W]
    Time_start=0;
    Time_end=5830;
    Avrg_Power_per_axis_sim4_orbit1=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim4_orbit1=sum(Avrg_Power_per_axis_sim4_orbit1)+6*0.005*Dutycycle
    Time_start=5830;
    Time_end=2*5830;
    Avrg_Power_per_axis_sim4_orbit2=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim4_orbit2=sum(Avrg_Power_per_axis_sim4_orbit2)+6*0.005*Dutycycle
    Time_start=2*5830;
    Time_end=3*5830;
    Avrg_Power_per_axis_sim4_orbit3=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim4_orbit3=sum(Avrg_Power_per_axis_sim4_orbit3)+6*0.005*Dutycycle
    Time_start=3*5830;
    Time_end=4*5830;
    Avrg_Power_per_axis_sim4_orbit4=sum(power_mt(Time_start/Ts_bdot+1:Time_end/Ts_bdot+1,:))*Dutycycle/((Time_end-Time_start)/Ts_bdot);
    Avrg_Power_total_sim4_orbit4=sum(Avrg_Power_per_axis_sim4_orbit4)+6*0.005*Dutycycle
    
end
```
</details>

### Usage

1. Set the desired simulation parameters.
2. Run the script.
3. View the generated plots and analyze the results.

### Script Structure

The script consists of several sections, each focusing on a specific aspect of the B-dot simulation and power calculation.

#### Simulation Setup

- `Simulate`: A flag indicating whether to run the simulations.
- `Plot_sim`: A flag indicating whether to generate plots.
- `Extra_stuff`: A flag indicating whether to perform additional calculations.

#### Angular Difference Calculation

- Calculates the angular difference between the nadir vector and the B-field vector over Aalborg (if `Extra_stuff` is enabled).

#### Bodeplots of Filter

- Generates Bode plots for the filter.

#### Filter Simulations

- Simulates the filter behavior and compares continuous and discrete B-dot data.

#### B-dot Simulation

- Conducts B-dot simulations under various conditions (temperature, angular velocity).
- Saves simulation data for further analysis.

#### Plot Figures

- Plots angular velocity and angle deviation data.
- Calculates and displays average power consumption for each simulation.

### B-dot Controller
Open up: `test/Bdot_control/bdot_control.mdl`

Simulink model of B-dot control.

[[/images/bdotSimSatelliteRotationsZoomedIn.svg|B-dot Satellite Rotations Damping]]

[[/images/BdotSimMagMoment.svg|B-dot Actuated Magnetic Moment]]

It DOES RUN, but visualization is missing so I don't know what it's doing [As per 21. march, 2024]

## Disturbance

### Disturbance Test
Open up: `test/disturbance/disturbance_test.mdl`

> **Simulink Model:** [`test/disturbance/disturbance_test.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/disturbance/disturbance_test.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/37df21dc-bfe9-4ecc-8514-7fb83d49aa54`

It DOES RUN, but visualization is missing so I don't know what it's doing [As per 21. march, 2024]

### Disturbance Plot
Open up: `test/disturbance/disturbance_test_plot.m`

<details>
<summary>MATLAB Code</summary>

```matlab
%% Disturbance test plot
close all
clear
clc

fontsize=12;

%simulate one orbit
sim('disturbance_test', 5830*10);

orbits=(JD(:)-JD(1))*14.81823818;
time_sec=(JD(:)-JD(1))*86400;

%% Figure 1
figure

%N_earth 
h = subplot(4,1,1);
set(h,'position',[0.1 0.05+0.03+0.20+0.20+0.03+0.20+0.03 0.85 0.20]); 
plot(orbits,sqrt(N_earth(:,1).^2+N_earth(:,2).^2+N_earth(:,3).^2))
set(gca,'xtick',[])
ylabel('Torque [Nm]','FontSize',fontsize);
legend('Source: Earth');
max_gravity_gradient=max(sqrt(N_earth(:,1).^2+N_earth(:,2).^2+N_earth(:,3).^2))
%title('Magnitude of Gravity Gradient Disturbance Torques','FontSize',fontsize);

%N_moon 
h=subplot(4,1,2);
set(h,'position',[0.1 0.05+0.03+0.20+0.20+0.03 0.85 0.20]); 
plot(orbits,sqrt(N_moon(:,1).^2+N_moon(:,2).^2+N_moon(:,3).^2))
set(gca,'xtick',[])
ylabel('Torque [Nm]','FontSize',fontsize);
legend('Source: Moon');
max_moon=max(sqrt(N_moon(:,1).^2+N_moon(:,2).^2+N_moon(:,3).^2))
%title('Magnitmax_moon=max(sqrt(N_moon(:,1).^2+N_moon(:,2).^2+N_moon(:,3).^2))ude of Moon Disturbance Torques','FontSize',fontsize);

%N_sun
h=subplot(4,1,3);
set(h,'position',[0.1 0.05+0.03+0.20 0.85 0.20]); 
plot(orbits,sqrt(N_sun(:,1).^2+N_sun(:,2).^2+N_sun(:,3).^2))
set(gca,'xtick',[])
ylabel('Torque [Nm]','FontSize',fontsize);
legend('Source: Sun');
max_sun=max(sqrt(N_sun(:,1).^2+N_sun(:,2).^2+N_sun(:,3).^2))
%title('Magnitude of Sun Disturbance Torques','FontSize',fontsize);

%N_zonal
h=subplot(4,1,4);
set(h,'position',[0.1 0.05 0.85 0.20]); 
plot(orbits,sqrt(N_zonal(:,1).^2+N_zonal(:,2).^2+N_zonal(:,3).^2))
xlabel('Orbit [-]','FontSize',fontsize);
ylabel('Torque [Nm]','FontSize',fontsize);
legend('Source: Zonal harmonics');
max_zonal=max(sqrt(N_zonal(:,1).^2+N_zonal(:,2).^2+N_zonal(:,3).^2))
%title('Magnitude of Zonal Harmonics Disturbance Torques','FontSize',fontsize);

%% Figure 2
figure

%N_mag_res
h=subplot(3,1,1);
set(h,'position',[0.1 0.065+0.25+0.05+0.25+0.05 0.85 0.26]);
plot(orbits,sqrt(N_mag_res(:,1).^2+N_mag_res(:,2).^2+N_mag_res(:,3).^2))
set(gca,'xtick',[])
ylabel('Torque [Nm]','FontSize',fontsize);
legend('Source: Magnetic residual');
max_mag_res=max(sqrt(N_mag_res(:,1).^2+N_mag_res(:,2).^2+N_mag_res(:,3).^2))
%title('Magnitude of Magnetic Residual Disturbance Torques','FontSize',fontsize);

%N_atmospheric
h=subplot(3,1,2);
set(h,'position',[0.1 0.065+0.25+0.05 0.85 0.26]);
plot(orbits,sqrt(N_atmospheric(:,1).^2+N_atmospheric(:,2).^2+N_atmospheric(:,3).^2))
set(gca,'xtick',[])
ylabel('Torque [Nm]','FontSize',fontsize);
legend('Source: Atmospheric drag');
max_drag=max(sqrt(N_atmospheric(:,1).^2+N_atmospheric(:,2).^2+N_atmospheric(:,3).^2))
%title('Magnitude of Atmospheric Drag Disturbance Torques','FontSize',fontsize);

%N_radiation
h=subplot(3,1,3);
set(h,'position',[0.1 0.065 0.85 0.26]);
hold on
plot(orbits,0.5*10^(-9)*eclipse,'r')
plot(orbits,sqrt(N_radiation(:,1).^2+N_radiation(:,2).^2+N_radiation(:,3).^2))
xlabel('Orbit [-]','FontSize',fontsize);
ylim([0 1.4*10^(-9)])
ylabel('Torque [Nm]','FontSize',fontsize);
legend('Eclipse indication (high=eclipse)','Source: Solar radiation');
box on
max_radiation=max(sqrt(N_radiation(:,1).^2+N_radiation(:,2).^2+N_radiation(:,3).^2))
%title('Magnitude of Solar Radiation Disturbance Torques','FontSize',fontsize);

%% Figure 3
figure

%N_totol
plot(orbits,disturbance_tot)
xlabel('Orbit [-]','FontSize',fontsize);
ylabel('Torque [Nm]','FontSize',fontsize);
%legend('Source: Total disturbance torque');
max_total=max(disturbance_tot)
%title('Magnitude of All Disturbance Torques','FontSize',fontsize);

%% Figure 4
figure

%Angular velocity
h=subplot(3,1,1);
set(h,'position',[0.1 0.065+0.25+0.065+0.25+0.065 0.85 0.26]);
plot(orbits,180/pi*omega_s(:,1),orbits,180/pi*omega_s(:,2),orbits,180/pi*omega_s(:,3))
xlabel('Orbit [-]','FontSize',fontsize);
ylabel('Angular velocity [deg/s]','FontSize',fontsize);
legend('X','Y','Z');
%title('Angular Velocity in SBRF','FontSize',fontsize);

%Attitude
h=subplot(3,1,2);
set(h,'position',[0.1 0.065+0.25+0.065 0.85 0.26]);
plot(orbits,180/pi*attitude(:,1),'X',orbits,180/pi*attitude(:,2),'X',orbits,180/pi*attitude(:,3),'X','MarkerSize',2)
xlabel('Orbit [-]','FontSize',fontsize);
ylim([-180 180]);
ylabel('Attitude [deg]','FontSize',fontsize);
legend('X','Y','Z');
%title('Attitude ECI to SBRF','FontSize',fontsize);

%Satellite trajectory
h=subplot(3,1,3);
set(h,'position',[0.1 0.065 0.85 0.26]);
hold on
rgb = imread('earth_map.jpg'); %picture generated with orbitron. The white star correponds to the TLE timestamp
image([-180 180],[90 -90],rgb);
set(gca,'YDir','normal')
set(gca,'ytick',[-90 -60 -30 0 30 60 90])
set(gca,'xtick',[-180 -150 -120 -90 -60 -30 0 30 60 90 120 150 180])
xlim([-180 180]);
ylim([-90 90]);
plot(sc_longitude,sc_latitude,'.')
xlabel('Longitude [deg]','FontSize',fontsize);
ylabel('Latitude [deg]','FontSize',fontsize);
legend('Satellite trajectory');
%title('Satellite Trajectory','FontSize',fontsize);
```
</details>

It DOES NOT run [As per 21. march, 2024]

## IGRF

International Geomagnetic Reference Field (IGRF) simulation and plot. 

### IGRF Test
Open up: `test/IGRF/igrf_test.mdl`

MATLAB model for International Geomagnetic Reference Field (IGRF) simulation. 

> **Simulink Model:** [`test/IGRF/igrf_test.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/IGRF/igrf_test.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/a7c742cb-6838-4370-aec8-488ac00f6bc2`

It DOES RUN, but visualization is missing so I don't know what it's doing [As per 22. march, 2024]

### IGRF Magnitude Plot on IGRF Map
Open up: `test/IGRF/igrf_test_plot.m`

This MATLAB script generates a plot of the total magnetic field intensity obtained from the International Geomagnetic Reference Field (IGRF) model on an IGRF map. It also compares the results with data obtained from a NOAA program.

<details>
<summary>MATLAB Code</summary>

```matlab
%% IGRF magnitude plot on IGRF map
% Clear command window
close all
clear
clc

% Run the 'igrf_test.mdl' file first with a total sample time of approximately 2 orbits
order = 13;
sim('igrf_test', 11650);

% Calculation of B field at 11 sample points and comparison with the program on the internet
% Program found on: http://www.ngdc.noaa.gov/geomagmodels/struts/calcIGRFWMM
% IGRF 10, 17/11-09 (spacecraft position from simulation has been used)
i = 7;
latitude_geodetic = sc_pos_phi(1+i*1000);
longitude = sc_pos_theta(1+i*1000);
Elevation = sc_pos_r(1+i*1000);

% Define differences between IGRF implementation and NOAA program
program(1) = 29381.2;
diff1 = num2str(B_field_tot(1+0*1000)-program(1),'%10.1f');
diff1 = sprintf(' %s', diff1);

program(2) = 42286.6;
diff2 = num2str(B_field_tot(1+1*1000)-program(2),'%10.1f');
diff2 = sprintf(' %s', diff2);

program(3) = 43875.5;
diff3 = num2str(B_field_tot(1+2*1000)-program(3),'%10.1f');
diff3 = sprintf(' %s', diff3);

program(4) = 22494.7;
diff4 = num2str(B_field_tot(1+3*1000)-program(4),'%10.1f');
diff4 = sprintf(' %s', diff4);
 
program(5) = 41675.2;
diff5 = num2str(B_field_tot(1+4*1000)-program(5),'%10.1f');
diff5 = sprintf(' %s', diff5);

program(6) = 35794.1;
diff6 = num2str(B_field_tot(1+5*1000)-program(6),'%10.1f');
diff6 = sprintf(' %s', diff6);

program(7) = 26766.5;
diff7 = num2str(B_field_tot(1+6*1000)-program(7),'%10.1f');
diff7 = sprintf(' %s', diff7);

program(8) = 41418.3;
diff8 = num2str(B_field_tot(1+7*1000)-program(8),'%10.1f');
diff8 = sprintf(' %s', diff8);

program(9) = 39325.2;
diff9 = num2str(B_field_tot(1+8*1000)-program(9),'%10.1f');
diff9 = sprintf(' %s', diff9);

program(10) = 25430.5;
diff10 = num2str(B_field_tot(1+9*1000)-program(10),'%10.1f');
diff10 = sprintf(' %s', diff10);

program(11) = 46095.4;
diff11 = num2str(B_field_tot(1+10*1000)-program(11),'%10.1f');
diff11 = sprintf(' %s', diff11);

program(12) = 25483.4;
diff12 = num2str(B_field_tot(1+11*1000)-program(12),'%10.1f');
diff12 = sprintf(' %s', diff12);

%% Plotting
figure
hold on;

% Size of font on x and y-label on plots
fontsize = 12;

% Create the 'background' axes (miller map projection)
ha = axesm('miller','PLineLocation',20); 

% Move the background axes to the bottom
uistack(ha,'bottom');      

% Load in a background image and display it using the correct colors 
I = imread('igrf_630km.jpg');              
hi = imagesc([-pi pi],[2.3 -2.3],I);
colormap gray

framem on; mlabel on; plabel on
setm(gca,'LabelFormat','signed','FontSize',fontsize)
axis normal
axis off

% Plot satellite trajectory and difference points
plotm(sc_pos_phi,sc_pos_theta,'.');

plotm(sc_pos_phi(1+0*1000),sc_pos_theta(1+0*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+0*1000),sc_pos_theta(1+0*1000),diff1,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+1*1000),sc_pos_theta(1+1*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+1*1000),sc_pos_theta(1+1*1000),diff2,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+2*1000),sc_pos_theta(1+2*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+2*1000),sc_pos_theta(1+2*1000),diff3,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+3*1000),sc_pos_theta(1+3*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+3*1000),sc_pos_theta(1+3*1000),diff4,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+4*1000),sc_pos_theta(1+4*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+4*1000),sc_pos_theta(1+4*1000),diff5,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+5*1000),sc_pos_theta(1+5*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+5*1000),sc_pos_theta(1+5*1000),diff6,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+6*1000),sc_pos_theta(1+6*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+6*1000),sc_pos_theta(1+6*1000),diff7,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+7*1000),sc_pos_theta(1+7*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+7*1000),sc_pos_theta(1+7*1000),diff8,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+8*1000),sc_pos_theta(1+8*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+8*1000),sc_pos_theta(1+8*1000),diff9,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+9*1000),sc_pos_theta(1+9*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+9*1000),sc_pos_theta(1+9*1000),diff10,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+10*1000),sc_pos_theta(1+10*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+10*1000),sc_pos_theta(1+10*1000),diff11,'FontSize',fontsize,'FontWeight','demi','color','r')
plotm(sc_pos_phi(1+11*1000),sc_pos_theta(1+11*1000),'Xr','MarkerSize',10,'LineWidth',2);
textm(sc_pos_phi(1+11*1000),sc_pos_theta(1+11*1000),diff12,'FontSize',fontsize,'FontWeight','demi','color','r')

hl = legend('Total Magnetic Field Intensity Contours [nT]','Satellite trajectory','Difference (IGRF implementation - NOAA) [nT]','Location','Best');
set(hl,'FontSize',fontsize);

%% IGRF10 order comparison
simulation_time = 11650;

% Calculate magnetic fields for different IGRF orders
order = 13;
sim('igrf_test', simulation_time);
B_field_tot_13 = B_field_tot;

order = 10;
sim('igrf_test', simulation_time);
B_field_tot_10 = B_field_tot;

order = 9;
sim('igrf_test', simulation_time);
B_field_tot_9 = B_field_tot;

order = 8;
sim('igrf_test', simulation_time);
B_field_tot_8 = B_field_tot;

order = 7;
sim('igrf_test', simulation_time);
B_field_tot_7 = B_field_tot;

order = 6;
sim('igrf_test', simulation_time);
B_field_tot_6 = B_field_tot;

% Convert JD to orbits since start time
% JD 2455153.19542 is
% CE 2009 November 17 16:41:24.3 UT  Tuesday
orbits = (JD(:)-JD(1))*14.81823818;

figure
hold on
plot(orbits, B_field_tot_13-B_field_tot_10, 'y', 'LineWidth', 1.5)
plot(orbits, B_field_tot_13-B_field_tot_9, 'b', 'LineWidth', 1.5)
plot(orbits, B_field_tot_13-B_field_tot_8, 'g', 'LineWidth', 1.5)
plot(orbits, B_field_tot_13-B_field_tot_7, 'r', 'LineWidth', 1.5)
plot(orbits, B_field_tot_13-B_field_tot_6, 'm', 'LineWidth', 1.5)
grid
set(gca, 'FontSize', fontsize)
hl = legend('13. and 10. order', '13. and 9. order', '13. and 8. order', '13. and 7. order', '13. and 6. order', 'Location', 'Best');
set(hl, 'FontSize', 10);
xlabel('Orbit', 'FontSize', fontsize);
ylabel('Difference in total magnetic field intensity [nT]', 'FontSize', fontsize);
box on

% Standard deviation calculation
difference1 = B_field_tot_13 - B_field_tot_10;
mean1 = mean(difference1);
n = length(difference1);
for i = 1:n
    temp(i) = (difference1(i) - mean1)^2;
end
standard_deviation_13_10 = sqrt(sum(temp)/n);

difference2 = B_field_tot_13 - B_field_tot_9;
mean2 = mean(difference2);
n = length(difference2);
for i = 1:n
    temp(i) = (difference2(i) - mean2)^2;
end
standard_deviation_13_9 = sqrt(sum(temp)/n);

difference3 = B_field_tot_13 - B_field_tot_8;
mean3 = mean(difference3);
n = length(difference3);
for i = 1:n
    temp(i) = (difference3(i) - mean3)^2;
end
standard_deviation_13_8 = sqrt(sum(temp)/n);

difference4 = B_field_tot_13 - B_field_tot_7;
mean4 = mean(difference4);
n = length(difference4);
for i = 1:n
    temp(i) = (difference4(i) - mean4)^2;
end
standard_deviation_13_7 = sqrt(sum(temp)/n);

difference5 = B_field_tot_13 - B_field_tot_6;
mean5 = mean(difference5);
n = length(difference5);
for i = 1:n
    temp(i) = (difference5(i) - mean5)^2;
end
standard_deviation_13_6 = sqrt(sum(temp)/n);

%% Noise characteristics (difference between 8th and 13th order models)
simulation_time = 4 * 11650;

order = 13;
sim('igrf_test', simulation_time);
B_field_tot_13 = B_field_tot;

order = 8;
sim('igrf_test', simulation_time);
B_field_tot_8 = B_field_tot;

orbits = (JD(:)-JD(1)) * 14.81823818;

difference = B_field_tot_13 - B_field_tot_8;
figure
hold on
plot(orbits, difference, 'k', 'LineWidth', 1.5)
grid
set(gca, 'FontSize', fontsize)
xlabel('Orbit', 'FontSize', fontsize);
ylabel('Difference in total magnetic field intensity [nT]', 'FontSize', fontsize);
xlim([0 orbits(simulation_time)]);
ylim([-110 110]);
box on

% Standard deviation calculation
mean = mean(difference);
n = length(difference);
for i = 1:n
    temp(i) = (difference(i) - mean)^2;
end
standard_deviation = sqrt(sum(temp)/n);
max_difference = max(difference);
min_difference = min(difference);

```
</details>

The script performs the following steps:

1. Initializes parameters and runs the `igrf_test` simulation model.
2. Calculates the magnetic field at specific sample points and compares the results with the NOAA program.
3. Plots the total magnetic field intensity contours on the IGRF map along with the satellite trajectory and differences between the IGRF implementation and NOAA data.
4. Compares the total magnetic field intensity obtained from different orders of the IGRF model.
5. Analyzes the noise characteristics by comparing the total magnetic field intensity between 8th and 13th order models.

#### Usage

- Ensure that the `igrf_test.mdl` file is run first with a total sample time of approximately 2 orbits.
- Ensure that you have MATLAB Mapping Toolbox installed.

#### Results

The script generates plots illustrating the total magnetic field intensity on the IGRF map, comparisons between different orders of the IGRF model, and noise characteristics between 8th and 13th order models.

[[/images/IGRF-order.png|IGRF Model Order Comparison (8th vs 13th order)]]

[[/images/igrf_630km.jpg|IGRF Magnetic Field Map at 630 km Altitude]]

Since the students don't have access to the MATLAB Mapping Toolbox, the script CAN NOT not be tested nor run. [As per 22. march, 2024]
FIX IT WITH IT-SUPPORT

## SatBall

### SatBall Testbed
Open up: `test/satball/satball.slx`

> **Simulink Model:** [`test/satball/satball.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/satball/satball.slx)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/c301fef0-80f0-418d-865b-438296d5b225`

#### Results with NO Simulation Rate Control.
> **Simulation Output:** Unthrottled simulation executes at maximum CPU speed without real-time throttling.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/efe90f46-1a72-4cc6-b1f9-22ecab4d28ab`

It DOES NOT RUN, due to missing Simulation Rate Control: ``Error: The System object name 'ExampleHelperSimulationRateControl' cannot be found. Enter a class name of a System object that is on the path, uses correct capitalization, and does not include the file extension.`` [As per 22. march, 2024]

### Attitude Estimation Data Processing

Open up: `test/satball/attitude_estimering_databehandling.m`

This MATLAB script analyzes sensor data obtained from a satellite. 

<details>
<summary>MATLAB Code</summary>

```matlab
clc
close all
clear all

% Load data - that doesn't EXIST hihi ;-;
load sensor-data.mat

% figure;
% ekf_q_s.plot;% hold on;
% title('');
% xlabel('Time [s]');
% ylabel('Quaternion [-]');
% legend('');
% 
% figure
% sm_q_error.plot;% hold off;
% title('');
% ylabel('Quaternion [-]');
% xlabel('Time [s]');

%% (True) Roll Pitch and Yaw from sensor measurements
%figure(1);

% calibrate magnetometer
mag = sat_mag.Data(:,:)';
mag_calib_matrix = [0.6339   -0.0215    0.0031;
                    0         0.5742    0.0418;
                    0         0         0.5785]*1.0e-03;
mag_calib_bias = [-8.8193 130.0580 202.0582]';

for i = 1:size(mag,2)
    mag_calibrated(:,i) = mag_calib_matrix*(mag(:,i) - mag_calib_bias);
end

% calculate roll, pitch and yaw from sensor data
for i = 1:length(sat_acc.Data(:,1))
    roll_t(i) = rad2deg(atan2(sat_acc.Data(i,2), sat_acc.Data(i,3)));
end
roll = smooth(roll_t(:), 125);

for i = 1:length(sat_acc.Data(:,2))
    pitch_t(i) = rad2deg(atan2(sat_acc.Data(i,1), sqrt(sat_acc.Data(i,2)^2 + sat_acc.Data(i,3)^2)));
end
 pitch = smooth(pitch_t(:),100);

for i = 1:length(sat_mag.Data(:,1))
    yaw(i,1) = rad2deg(atan2(mag_calibrated(1,i), mag_calibrated(2,i)));
end

true = [roll pitch yaw];

ts = size(true(1:870,1),1)/10;
x1 = 0:0.1:(ts-0.1);

% figure
% plot(x1, true(1:870,:));% hold on;
% legend('Roll','Pitch','Yaw');
% xlabel('Time [s]');
% ylabel('Angle [deg]');
% title('True euler angles');

% ekf_q_s.plot
% hold off;
%% 

% Extract quaternion data from the loaded data
for i = 1:size(ekf_q_s.Data,3)
    ekf_q(1,i) = ekf_q_s.Data(4,:,i);
    ekf_q(2,i) = ekf_q_s.Data(1,:,i);
    ekf_q(3,i) = ekf_q_s.Data(2,:,i);
    ekf_q(4,i) = ekf_q_s.Data(3,:,i);
end

for i = 1:size(ekf_q,2)
    a = quat2eul(ekf_q(:,i)');
    deg_g_s_t(:,i) = rad2deg(a);
    deg_g_s(:,i) = deg_g_s_t(:,i)';
end

% Reorder Euler angles  - fusk
tmp = deg_g_s(1,:);
deg_g_s(1,:) = deg_g_s(3,:);
deg_g_s(3,:) = tmp;

% Reorder Euler angles - mere fusk
tmp = deg_g_s(1,:);
deg_g_s(1,:) = deg_g_s(2,:);
deg_g_s(2,:) = tmp;

% figure
% plot(x1, deg_g_s(1,1:870), x1, deg_g_s(2,1:870), x1, deg_g_s(3,1:870))
% legend('x','y','z');

%% Calculate estimation error
for i = 1:size(deg_g_s,2)
    est_error(:,i) = true(i,:)' - deg_g_s(:,i);
    est_error_norm(i) = sqrt(est_error(:,i)'*est_error(:,i));
end

% figure;
% plot(x1, true(1:870,1),x1, true(1:870,2),x1, true(1:870,3))
% title('true');
% 
% figure;
% plot(x1, deg_g_s(1,1:870),x1, deg_g_s(2,1:870),x1, deg_g_s(3,1:870))
% title('est');
% 
% figure;
% plot(x1, est_error(1,1:870),x1, est_error(2,1:870),x1, est_error(3,1:870))
% title('est error');

% figure;
% plot(est_error_norm)
% title('error norm');

ts = size(est_error_norm(1:855),2)/10;
x = 0:0.1:(ts-0.1);

figure
plot(x,est_error_norm(1:855))
%legend('Estimation error');
title('');
xlabel('Time [s]');
ylabel('Angular Error [deg]');
grid on;
grid minor;

matlab2tikz('tikz/attitude_error_est_norm.tikz', 'height', '\figureheight', 'width', '\figurewidth');

%figure;
%plot(x,true_euler_data(1:855))

%figure;
%plot(x,deg_g_s(1:855))
```
</details>

The script performs the following steps:

- Loads sensor data from the file `sensor-data.mat` - that doesn't EXIST hihi ;-;
- Calibrates the magnetometer data.
- Calculates roll, pitch, and yaw angles from sensor data.
- Compares the true (measured) roll, pitch, and yaw angles with the estimated values obtained from an Extended Kalman Filter (EKF).
- Computes the estimation error and its norm over time.
- Plots the angular error over time.

#### Usage

Ensure that the file `sensor-data.mat` containing sensor data is in the MATLAB path.

#### Results

The script generates a plot illustrating the angular error over time between the true and estimated roll, pitch, and yaw angles.

The script DOES NOT run due to missing data, but if dummy data is provided perhaps it runs [As per 22. march, 2024].

#### Additional Notes
There is also a control version: `test/satball/control_test_databehandling.m`

**Data Processing:**
- **Normal Code:** 
  - Calibrates magnetometer data.
  - Calculates true Euler angles from sensor measurements.
- **Control Code:** 
  - Skips calibration and directly computes Euler angles from EKF quaternion data.

**Visualization:**
- **Normal Code:** 
  - Plots true Euler angles and estimation error.
- **Control Code:** 
  - Focuses on plotting Euler angles from EKF quaternion data.

**Conversion:**
- Both codes use `quat2eul` function but differ in subsequent processing of Euler angles.

**Time Range and Plotting:**
- Normal code uses a time range of 0 to 87 seconds for plotting.
- Control code uses a time range of 0 to 73 seconds.

**Other Differences:**
- Normal code calculates and plots estimation errors.
- Control code focuses on visualizing results directly obtained from EKF quaternion data.

In summary, the normal code is more comprehensive, involving additional data processing steps and visualization of true Euler angles and estimation errors, while the control code focuses more on visualizing results directly from the EKF quaternion data.

### EKF Data Plot
Open up `/test/satball/ekf_sim_plots_to_slides.m`

This MATLAB script loads EKF (Extended Kalman Filter) simulation data from the file `ekf_sim_data-160620.mat` and generates a plot displaying the quaternion values (`q1`, `q2`, `q3`, `q4`) along with the estimation error over time.

<details>
<summary>MATLAB Code</summary>

```matlab
% Clear command window
clc

% Close all figures
close all

% Clear workspace variables
clear all

% Load data from the file 'ekf_sim_data-160620.mat'
load ekf_sim_data-160620.mat

% Plot quaternion components from the EKF simulation
subplot(2,1,1)
ekf_q_s.plot
legend('q1','q2','q3','q4');
title('');
ylabel('[-]');
xlabel('');

% Plot estimation error from the EKF simulation
subplot(2,1,2)
ekf_est_error.plot
legend('Estimation error');
title('');
ylabel('Error [deg]');
xlabel('Time [s]');

% Convert the plot to TikZ format for use in LaTeX
matlab2tikz('test/satball/tikz/ekf_sim_q_og_est_error_slides.tikz', 'height', '\figureheight', 'width', '\figurewidth');

```
</details>

#### Results

> **Attitude Estimation Results:** EKF attitude state convergence curves during satellite attitude maneuvering.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/67ea8e0b-8d26-4d35-a4c2-92db741bcd48`

This script plots the quaternion values (`q1`, `q2`, `q3`, `q4`) and the estimation error over time using the provided simulation data. The resulting plot is saved as a TikZ file for LaTeX documents as well

### EKF Simulation
Open up: `test/satball/ekf_simulation.slx`

> **Simulink Model:** [`test/satball/ekf_simulation.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/satball/ekf_simulation.slx)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/eaf54c66-f113-465e-90ea-6cc97263c6ea`

It DOES NOT run due to many errors I don't want to explain [As per 22. march, 2024]

### ROS test
Open up: `test/satball/ros_test.slx`

> **Simulink Model:** [`test/satball/ros_test.slx`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/satball/ros_test.slx)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/04d4bffc-dae2-45ce-a5d7-08fe941d58b8`

It DOES NOT RUN, due to missing Simulation Rate Control: ``Error: The System object name 'ExampleHelperSimulationRateControl' cannot be found. Enter a class name of a System object that is on the path, uses correct capitalization, and does not include the file extension.`` [As per 22. march, 2024]

### EKF Test
Open up: `test/satball/ekf_test.m`

This MATLAB script initializes variables and performs an Extended Kalman Filter (EKF) estimation for satellite attitude. It defines initial quaternion values (`q_s_c`, `q_s_tetra`), initial state (`x0`), control inputs (`u`), sensor measurements (`acc`, `gyro`, `mag`, `rw_omega`), and time step (`dt`). The EKF algorithm is applied iteratively to estimate the state vector `x_hat` using the measured sensor data and control inputs.

<details>
<summary>MATLAB Code</summary>

```matlab
clc
close all
clear all

% Initial quaternion for the satellite attitude estimation
q_s_c = qunit([0.0218   -0.0064   -0.0153    0.9996]); % Corrected quaternion
q_s_tetra = [0 0 -1 0]; % Quaternion for tetrahedral arrangement

% Initial states and biases
q_s_0 = [0 0 0 1]; % Initial quaternion
omega_0 = [0 0 0]; % Initial angular velocity
acc_bias_0 = [0 0 0]; % Initial accelerometer bias
gyro_bias_0 = [0 0 0]; % Initial gyroscope bias
mag_bias_0 = [0 0 0]; % Initial magnetometer bias
omega_rw = [800 800 800 800]; % Gyroscope random walk

% Initial state vector
x0 = [q_s_0 omega_0 omega_rw]';

% Control input
u = ones(4,1)*1.5; % Constant control input

% Sensor measurements
acc = [0 0 1]; % Accelerometer measurement
gyro = [0 0 0]; % Gyroscope measurement
mag = [1 0 0]; % Magnetometer measurement
rw_omega = [800 800 800 800]*0; % Gyroscope white noise

% Measurement vector
z_meas = [acc gyro mag rw_omega]';

% Time step
dt = 1;

% EKF iteration
for i = 1:1
    [x_hat,phi,H] = satball_ekf(z_meas,u,x0,dt,q_s_c',q_s_tetra');
    
    % Observability analysis
    Ob = rank(obsv(phi,H)); % Rank of observability matrix
    unob(i) = length(phi) - Ob; % Unobservable states count
end
```
</details>

#### Usage

Ensure that all required variables are properly initialized before running the script. Adjust the parameters such as initial quaternion values, control inputs, sensor measurements, and time step as needed for specific applications.

#### Results

This script iteratively applies the EKF algorithm to estimate the satellite attitude state vector `x_hat`. It also calculates the observability matrix rank `Ob` and the number of unobservable states `unob` for each iteration.

It DOES NOT RUN, due to not knowing how to initialize the function or variable `satball_ekf` [As per 22. march, 2024].

### Magnetic Field Analysis
Open up: `test/satball/mag_rot_quat.m`

This MATLAB script calculates the magnetic field vector at the location of AAU Student Space using the provided coordinates and magnetic field parameters. It applies rotation matrices to align the magnetic field vector with the coordinate axes, considering declination and inclination angles. The script then converts the rotation matrix to a quaternion representation and computes the normalized magnetic field vector.

<details>

<summary>MATLAB Code</summary>

```matlab
clc
close all
clear all

% Magnetic field at AAU Student Space
% Coordinates: 57.014361°N 9.9862139°E 
% Magnetic field vector [19-05-2016]: 
% Declination: 2.5911°    [+ East, - West]
% Inclination: 70.8975°   [+ Down, - Up]

% Rotation matrix for adjusting magnetic field to local coordinates
Rx = [1     0               0;          % No rotation around x-axis
      0     cosd(-70.8975)  -sind(-70.8975);  % Rotation around y-axis
      0     sind(-70.8975)  cosd(-70.8975)]; % Rotation around y-axis

% Ry = [cosd(-70.8975) 0 -sind(-70.8975);
%       0              1  0;
%       sind(-70.8975) 0  cosd(-70.8975)];

% Rotation matrix for adjusting magnetic field to local coordinates
Rz = [cosd(-2.5911) -sind(-2.5911) 0;    % Rotation around z-axis
      sind(-2.5911)  cosd(-2.5911) 0;    % Rotation around z-axis
      0              0             1];   % No rotation around z-axis

% Combine the rotation matrices
Rzx = Rz*Rx;

% Convert rotation matrix to quaternion representation
q_zx = rotm2quat(Rzx); % q0 as real part
q_zx_q4 = [q_zx(2) q_zx(3) q_zx(4) q_zx(1)]' % q4 as real part

% Magnetic field vector
% v_m = [0 1 0]*Rzx
v_m = [0.1633 0.1529 0.9746]';

% Normalize the magnetic field vector
v_hat_m = v_m/norm(v_m)

% Rotation matrix for another set of adjustments
Ry = [cosd(180) 0 -sind(180);    % Rotation around y-axis
      0              1  0;       % No rotation around y-axis
      sind(180) 0  cosd(180)];   % Rotation around y-axis

Rz = [cosd(-90) -sind(-90) 0;    % Rotation around z-axis
      sind(-90)  cosd(-90) 0;    % Rotation around z-axis
      0              0             1];   % No rotation around z-axis
  
% Combine the rotation matrices
Rzx = Rz*Rx;

% Convert rotation matrix to quaternion representation
q_zx = rotm2quat(Rzx); % q0 as real part
q_zx_q4 = [q_zx(2) q_zx(3) q_zx(4) q_zx(1)]' % q4 as real part

```
</details>

#### Usage

Ensure that the script is run in a MATLAB environment with the necessary toolboxes installed. Modify the script parameters, such as the coordinates and magnetic field parameters, to analyze different locations or magnetic field characteristics.

#### Results
```matlab
% Resulting Normalized Magnetic Vector and Quaternion:
v_hat_m = [0.1633; 0.1529; 0.9746];
q_zx_q4 = [0.0163; 0.5792; -0.0116; 0.8150];
```



The script outputs the quaternion representation of the rotation matrix, with the real part (q0) as the last element. It also provides the normalized magnetic field vector aligned with the adjusted coordinate axes. These results offer insights into the orientation and magnitude of the magnetic field at the specified location.

### Magnetic Field Calibration
Open up: `test/satball/magCalib.m`

This MATLAB script performs magnetic field calibration using the raw magnetic field data collected from satellite sensors. It saves the raw data to a file named `magDataRaw.mat` and extracts the magnetic field components along the x, y, and z axes. The script then visualizes the raw magnetic field data in a 3D plot. Afterward, it applies calibration to the magnetic field data to compensate for sensor biases and distortions.

<details>
<summary>MATLAB Code</summary>

```matlab

% Clear command window
clc

% Close all figures
close all

% Save magnetometer data to 'magDataRaw.mat'
save('magDataRaw.mat','sat_mag');

% Extract magnetometer data along x, y, and z axes
mag_x = sat_mag.Data(:,1);
mag_y = sat_mag.Data(:,2);
mag_z = sat_mag.Data(:,3);

% Plot magnetometer data in 3D
figure;
plot3(mag_x,mag_y,mag_z,'*');
axis equal

% Combine magnetometer data into a matrix H
H = [mag_x mag_y mag_z];
% Display the size of matrix H
size(H)

% Perform magnetometer calibration
[U, c] = MgnCalibration(H);

% Correct magnetometer readings using calibration parameters
for i = 1:size(H,1)
    w(i,:) = (U*(H(i,:)' - c))';
end

% Plot calibrated magnetometer data in 3D
figure;
plot3(w(:,1),w(:,2),w(:,3),'*');
axis equal

% Set the vector v_mag
v_mag = [0.1145 0.3459 0.8283];

```
</details>



#### Usage

Prior to running the script, ensure that raw magnetic field data is available or simulated. Adjust the script parameters, such as the file name for saving raw data and the calibration method, as needed.

#### Results

The script outputs visualizations of the raw and calibrated magnetic field data. The 3D plot of the raw magnetic field data provides insights into its distribution and possible biases. After calibration, the calibrated magnetic field data is visualized to demonstrate the effectiveness of the calibration process. Additionally, the calibrated magnetic field vector `v_mag` is provided for further analysis or applications.

## SGP4 Test MATLAB Model

Open up: `test/SGP4/sgp4test.mdl`

The SGP4 Test MATLAB model implements the Simplified General Perturbations 4 (SGP4) algorithm, which is used for predicting the orbits of Earth-orbiting objects, such as satellites. Developed by Ken Cranford and T.S. Kelso, SGP4 incorporates various gravitational perturbations and environmental factors to provide accurate predictions of a satellite's position and velocity over time.

> **Simulink Model:** [`test/SGP4/sgp4test.mdl`](https://github.com/elomarjc/advanced-control-digital-systems/blob/main/space_simulator_wiki_version/test/SGP4/sgp4test.mdl)
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/e270162b-1e62-4d93-842d-668995dec2ba`

#### Results
From scope:

> **Scope (Position):** Orbit position vector trajectory $(X, Y, Z)$ in ECI coordinates over time.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/883a9255-5d79-40c2-8f57-37577c1f55df`

From scope 1:

> **Scope 1 (Velocity):** Orbit velocity vector trajectory $(V_x, V_y, V_z)$ in ECI coordinates over time.
>
> ℹ️ *Billede ikke offentligt tilgængeligt (kræver tilladelse til AAU Satlab repo):* `https://github.com/aausat/space_simulator/assets/55316370/b08a9cf3-8be4-4c3b-b52d-6ce3f65c38f9`

It DOES RUN, but I don't know what it's doing [As per 22. march, 2024]




<!--- Template - commented out

## xx

### xxxx
Open up: `test/xx/xx.mdl`

It DOES RUN, but visualization is missing so I don't know what it's doing [As per 22. march, 2024]

### xxxx
Open up: `test/xx/xx.m`

It DOES NOT run [As per 22. march, 2024]

<details>
<summary>MATLAB Code</summary>

```matlab

```
</details>

--->
