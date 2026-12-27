# Procesregulering 2 – Process Control

Exam project, 3rd semester – Automation Technology, EK Copenhagen.

PLC control of a Festo MPS PA Compact Workstation with PID regulation.

**Used in this project:** Siemens S7-1500, TIA Portal, PLCSIM, WinCC, Festo MPS PA Compact Workstation

**Highlights**
- PID control and tuning
- Custom PID function block in SCL ([source code](FB_MinPID.scl)) with anti-windup and bumpless manual/auto transfer
- Control of level, flow, pressure and temperature, plus cascade control (level/flow)
- Step sequence with alarms and process stop, operated from an HMI
- Tested in PLCSIM and on the real system
## Screenshots

**HMI in operation**

![HMI](images/hmi.png)

**Cascade structure: level (outer loop) and flow (inner loop)**

![Cascade structure](images/cascade-structure.png)

**Level control: setpoint steps 2 → 4 → 6 L**

![Level steps](images/level-steps.png)

**Cascade control during a flow disturbance**

The level dropped 1.02 L, compared with 1.58 L using level control alone (about 35 % less).

![Cascade](images/cascade.png)

More figures are in the [images](images) folder.

## Report

The project has been assigned in and is awaiting assessment (oral test in Jan. 2027).
The report will be published here after grading.
