Automated Pneumatic Assembly & Riveting Station (PLC)

🛠️ Physical Process & Plant InstrumentationThe logic is engineered to map seamlessly to standard industrial field devices and pneumatic actuators:

Digital Inputs (Sensors & HMI):MasterStart: NO operator panel pushbutton to arm the station.PartPresent: Photoelectric proximity sensor detecting material at the work cell.ClampExtended / ClampRetracted: Magnetic reed switch sensors monitoring the clamping cylinder's exact stroke limits.RivetExtended / RivetRetracted: Magnetic reed switch sensors validating the pneumatic riveting tool's upper and lower positions.EstopOK: Dual-channel hardware Emergency Stop safety relay loop (NC contact, drops out on trip).

Digital Outputs (Actuators):ConveyorRun: Pilot signal to a Variable Frequency Drive (VFD) or motor contactor.ClampSol / RivetSol: 24VDC solenoids controlling 5/2-way directional pneumatic control valves.CycleComplete / CycleFault: Status pilot lights and upstream/downstream PLC handshaking bits.

🔒 Advanced Industrial Control Patterns
1. Finite State Machine (FSM) ArchitectureInstead of relying on fragile, cascaded relay interlocking, the program implements a numerical index state machine (SequenceStep). This method ensures strict, non-overlapping step transitions (0 - 10 - 20 - 30 - 40 - 50), which is the standard architecture across the automotive and heavy manufacturing industries.
2. Single-Coil Destination Mapping (Anti-Destructive Bit Reference)To prevent race conditions and abide by strict compiler restrictions, every physical output coil (OTE) appears exactly once at the end of the program. Actuator states across different steps are mapped dynamically using parallel numerical comparison branches.
3. Hardware Fail-Safe & Timeout ProtectionAn internal tracking timer (StepTimer) monitors physical execution times. 
If a pneumatic cylinder gets stuck, experiences a pressure drop, or a reed sensor fails to report within 5.0 seconds (TimeoutLimit), the PLC triggers a critical CycleFault and safely aborts the active sequence.
4. Zero-State Hard Reset (Emergency Stop)If the safety loop drops out (EstopOK = 0), the logic instantly clears the sequence step back to 0.0, forces a zero-value dump on all accumulated timers through math functions, and completely drops power to the pneumatic valve solenoids to prevent hazardous erratic movements.

🚀 Embedded Unit Testing Suite (TDD)The architecture includes an automated testing framework checking 7 critical physical scenarios across PLC scan intervals:Conveyor Feeding: Validates the motor starts when the cell is empty.Part Intercept: Checks immediate conveyor braking and clamp firing when a part breaks the light beam.Mechanical Clamping: Verifies sequence progression upon hardware feedback confirmation.Tool Execution: Tests the tool driving down and reversing upon lower boundary limit detection.Tool Retreat: Ensures clamp safety interlocks stay closed until the riveting head is fully clear.Station Handshaking: Signals automated line clearance after successful cycle termination.Predictive Diagnostics (Timeout): Simulates a jammed cylinder to verify the fault latching mechanism works flawlessly.
