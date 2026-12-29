# DC Motor Speed Control with PI Controller

MATLAB/Simulink and Simscape project for controlling the speed of a DC motor and testing its response to a sudden mechanical load.

## Objective

- Maintain the motor speed at **1500 rpm**
- Observe the response when a load torque is applied suddenly
- Verify that the controller returns the speed to the target
- Measure how motor current and supply voltage change during the load disturbance

## Model

![Simulink model](images/model.png)

The model includes:

- DC motor electrical model: resistance, inductance, and electromechanical conversion
- Mechanical model: inertia and rotational damping
- Controlled voltage source driven by a PI controller (PID block with D = 0)
- Speed feedback in rpm
- Error calculation: `error = 1500 - actual speed`
- Sudden load test using a step torque input
- Current and voltage measurements

## Motor parameters

| Parameter | Value |
|---|---:|
| Armature resistance | 2 ohm |
| Armature inductance | 0.005 H |
| Motor constant K | 0.05 V·s/rad |
| Rotor/load inertia | 0.001 kg·m² |
| Rotational damping | 0.0005 N·m·s/rad |
| Target speed | 1500 rpm |
| Load torque step | 0.05 N·m at t = 1 s |

## Controller settings

| Parameter | Value |
|---|---:|
| P | 0.015 |
| I | 0.05 |
| D | 0 |
| Output limits | 0 to 24 V |

## Results

### Speed response

![Speed response](images/speed-response.png)

- The motor reached approximately **1506 rpm** before the load test.
- A **0.05 N·m** load torque was applied at **t = 1 s**.
- The speed dropped temporarily, then recovered to approximately **1499.7 rpm**.
- Final steady-state error was **less than 1 rpm**.

### Current and voltage response

![Current and voltage response](images/current-voltage.png)

- Starting current peaked at approximately **11 A**.
- Current settled near **1.9 A** before the load and increased to about **3 A** after the load.
- Supply voltage decreased from about **22.5 V** during startup to about **11.5 V**, then increased to about **13.7 V** after the load so the controller could restore the target speed.

## Project files

- `models/DC_Motor_Open_Loop.slx` — open-loop motor model
- `models/DC_Motor_PID_Control.slx` — initial PI speed-control model
- `models/DC_Motor_PID_Load_Test.slx` — sudden-load test model
- `models/DC_Motor_PID_Final.slx` — final model with current and voltage measurements

## What I learned

- How electrical and mechanical motor dynamics interact through back EMF and torque
- How inertia affects acceleration and damping affects steady-state speed
- How proportional and integral control affect overshoot, settling, and steady-state error
- How a feedback controller compensates for a sudden mechanical load by increasing voltage and current

## CV bullet

Built a MATLAB/Simulink DC motor speed-control model using a PI controller; maintained 1500 rpm and recovered to 1499.7 rpm after a sudden 0.05 N·m load torque.
