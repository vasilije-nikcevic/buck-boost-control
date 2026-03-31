# Buck-Boost Converter Control Analysis



This project presents the modeling, control design, and performance evaluation of a buck-boost DC-DC converter using both linear and nonlinear control strategies.



The goal is to analyze different control approaches in terms of:

- transient response

- noise sensitivity

- robustness to parameter variations

- steady-state accuracy



---



## Project Structure



The project is divided into three main parts:



### 1. Linear Control

- System modeling and equilibrium point calculation

- Linearization of the nonlinear model

- Transfer function derivation

- Controller design:

  - PI controller (manual tuning and root locus)

  - Dynamic inversion-based controller

  - Ziegler–Nichols tuned PID

- Performance evaluation:

  - Step response

  - Step disturbance

  - Noise influence

  - Robustness to inductance variation



---



### 2. Nonlinear Control

Implementation and analysis of nonlinear control strategies:



- Feedback Linearization (FL)

- Sliding Mode Control (SMC)

- Enhanced variants:

  - FL + Integrator

  - SMC + Integrator

  - Boundary Layer SMC + Integrator



Focus:

- elimination of steady-state error

- robustness to disturbances

- improved tracking performance



---



### 3. Comparative Analysis

Final comparison of selected controllers:

- PI (linear)

- Feedback Linearization + Integrator

- Boundary Layer SMC + Integrator



Comparison criteria:

- transient behavior

- noise rejection

- robustness to parameter uncertainty



---



## Tools Used



- MATLAB

- Simulink

- Control System Toolbox



---



## Simulation Features



The simulations include:

- Time-domain responses

- Noise injection

- Parameter variation (e.g., inductance changes)

- Automated figure export



---



## Key Highlights



- Complete workflow from nonlinear model → linearization → control design

- Comparison between classical and advanced nonlinear control methods

- Practical evaluation under noise and parameter uncertainty

- Modular and well-structured simulation setup



---



## How to Run



1. Open MATLAB

2. Navigate to the desired project part

3. Run the corresponding `.m` script

4. Ensure required `.slx` models are in the MATLAB path

Due to the computational load (multiple simulations and figure generation), 
it is recommended to run the script section-by-section (using MATLAB cell execution)
for smoother visualization and interaction with plots.



---

## Final Comparison Results

The following figures summarize the performance comparison between the selected controllers under step response, disturbance rejection, noise, and robustness scenarios.

### Step Response
![Step Response](3_comparative_analysis/results/step_response_comparison.png)

### Step Disturbance
![Step Disturbance](3_comparative_analysis/results/step_disturbance_comparison.png)

### Noise Robustness (Control signal)
![Noise](3_comparative_analysis/results/control_signal_comparison_noise.png)

### Step Response Robustness
![Step Response Robustness](3_comparative_analysis/results/step_response_robustness_comparison.png)

### Step Disturbance Robustness
![Step Disturbance Robustness](3_comparative_analysis/results/step_disturbance_robustness_comparison.png)

---



## Authors

This project was developed as part of a university course.

- Vasilije Nikčević  
- Uroš Milovanović

