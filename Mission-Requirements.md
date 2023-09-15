## Level 1
1. The spacecraft shall conform fully to the latest version of the 1U CubeSat Design Specification.
2. The spacecraft shall be capable of operating in a 450-700 km altitude sun-synchronous orbit.
3. The spacecraft shall be capable of detumbling to a residual angular velocity of at most 3 degrees/sec.
4. The spacecraft shall demonstrate attitude determination errors less than 15 degrees.
5. The spacecraft shall demonstrate orbit determination errors less than 50 kilometers.
6. The spacecraft shall downlink at least one image of the Earth in at least VGA (640x480) resolution.

## Level 2

### Mechanical
#### Structural
1. The CubeSat shall fit into to the 1U bounding box of 10 x 10 x 10 cm and weigh between 1.5kg and 2.0 kg as per CDS 2.2.10. The center of gravity shall fall within +/- 2 cm along all axes as per CDS 2.2.11.
> Verification/Test: CAD chassis models will be designed based on standard CubeSat chassis manufacturers. Furthermore, the CubeSat Inspection and Fit-Check Procedure and 1U CubeSat Acceptance List will be used to verify the CubeSat meets the dimensional requirements outlined in Cal Poly CubeSat Laboratory CubeSat Design Specification Appendix B, Rev 14.1. Dimension requirement constraints will be verified both in CAD modeling software and with 3D printed prototypes prior to CubeSat construction.
2. The internal Cubesat structure will consist of a stack of printed circuit boards (number TBD), all conforming to CDS section 2.3.
> Verification/Test: Different stack configurations and connection ideas will be 3D printed to evaluate fit within the CubeSat chassis.  
3. Three identical CubeSat prototypes should be built.
> Verification/Test: These models shall be identical to the flight model and may be used for qualification testing by the Launch Provider.
4. The CubeSat shall interface with the CubeSat deployer without damage to the deployer or other potential CubeSats sharing the deployer.
> Verification/Test: Deployment will be simulated using 3D printed models of both the CubeSat and the Dispenser to ensure proper fit. Rails will be designed adhering to the CubeSat Design Specifications Rev 14.1 document, regarding roughness and dimensions. This will be specified once the pod type is determined. Furthermore, the resulting tumbling by the spring-loaded internal deployment plate will be simulated. 
#### Thermal
5. The CubeSat shall utilize passive methods for temperature regulation and control of all on board components.
> Verification/test: Simulate a steady environment of the orbit our CubeSat will encounter to initially validate the design is passively cold biased. Perform a steady state Thermal Vacuum test at these same levels to ensure the CubeSat is passively cold biased.
6. The CubeSat shall employ and utilize known techniques and materials for temperature control from NASA SOA Small Spacecraft Technology 7.0 Thermal Control and CDS 2.2.12.
> Verification/test: Verify and select only tested/approved aerospace grade materials and techniques from the following specifications. All selected materials shall be documented in a system wide BOM.
7. The CubeSat shall maintain operating temperatures for all on board components including but not restricted to PCB’s, solar panels, transmitters, cameras, GPU, actuators, sensors, and batteries.
> Verification/test: The system will first be simulated through all stages of the mission using Thermal Desktop to thermally validate the design. Transient and steady state TVAC tests at these same levels will then be completed to ensure all components stay within operating limits during the entire duration of the mission. These results will then be cross checked against our initial Thermal Desktop simulations to further validate the design.
#### Coms/Ops
8. Antenna deployment shall comply with CDS 2.4.4 and deploy at a minimum 30 minutes after dispenser ejection.
> Verification/test: Antenna deployment will be verified across a variety of 3D printed models and flight units. A flight unit will be subjected to simulated mission operations to test the deployable under critical conditions. The precise control of the antenna’s deployment under these conditions will verify the deployable’s compliance with CDS 2.4.4.
9. The CubeSat shall comply with CDS 2.3.8 and have at least three independent inhibits to prohibit the inadvertent release of any deployable structures.
> Verification/test: Mission operations should be simulated to test redundancy of the inhibitory devices. A signal should be sent to operate the deployables with one of the independent inhibitory devices active to ensure no release is caused. This should be completed with each device to ensure their individual effectiveness. Finally a full scale test should be performed with all 3 inhibitory devices active. 
#### Vibration
10. The CubeSat shall undergo random vibration testing as defined specifically by the Launch Provider.
> Verification/test: Sinusoidal and random vibration testing will be performed through the use of an outside vendor. The CubeSat will be subjected to levels and duration as defined specifically by the Launch Provider. If these metrics are not provided, the testing environment and requirements shall be defined by the General Environmental Verification Standard (GEVS, GSFC-STD-7000A) instead. Random vibration testing ensures the safety of CubeSats, dispenser, and the primary launch vehicle payload.
#### Off-gassing
11. The CubeSat materials shall exhibit Total Mass Loss (TML) of less than or equal to 1.0% and a Collected Volatile Condensable Material (CVCM) of less than or equal to 0.1%.
> Verification/test: A NASA-approved list of low out-gassing materials (https://outgassing.nasa.gov/outgassing-data-table) will be consulted during CubeSat construction to prevent contamination of other spacecraft during launch. Thermal bake-out testing will likely not be required if all materials fall within the list or are coated with materials on the list. 

### Avionics
#### Power
1. A power budget shall be created to ensure that any one component or process does not consume more power than is sourced for a single orbit around the earth, including the times when the satellite is not in direct sunlight.
> Verification/test: Datasheets from selected components, modeled timeline of power expense, and modeled timeline of power sourcing for best, average, worst-case orbits will be used to verify power budget efficacy.
2. The satellite shall have batteries onboard with enough maximum energy storage to power all devices and run all operating procedures for each orbit.
> Verification/test: Modeled timeline of power expense for best, average, and worst-case orbits will be used to verify power storage levels.
3. Satellite shall have solar panels to generate power for the all of the satellite’s components. The satellite must source more power than is expended on average for each complete orbit.
> Verification/test: Place the satellite solar panels in the sun, adjusting for atmospheric and incidence angle effects, and ensure that we are sourcing expected power based on the panel’s datasheet. This verification can also be done using a sun simulator.
4. The satellite shall be able to control the power consumption of all onboard sensors, actuators, computing modules, and RF modules to ensure that we can source enough power for critical functions. This control includes turning off power to certain components or placing into a “sleep” mode.
> Verification/test: Place satellite into standard operating modes as well as low power modes and ensure that power consumption aligns with power budget and power timeline.
5. The satellite shall have an onboard battery management unit so that informed power-expense decisions can be made about running certain procedures at any time.
> Verification/test: Requires testing proper function of the BMU. Will also require creating fake data and testing (unit/integration) runtime decisions made based on battery levels.
#### Software
1. The satellite shall follow a fault-tolerant design and have backup procedures in place in case of critical component failures. The satellite shall monitor code execution and reset if it crashes.
> Verification/test: Fault injection and verification of proper response.
2. The satellite shall provide an interface for activating/deactivating the magnetic torque coils for attitude control algorithms.
> Verification/test: Code peer reviews, unit testing, and integration testing.
3. The satellite shall provide an interface for activating cameras to capture images and collect image data from each camera with the main control unit.
> Verification/test: Code peer reviews, unit testing, and integration testing.
4. The satellite shall provide an interface for transferring images collected by the main control unit to the machine learning compute module.
> Verification/test: Code peer reviews, unit testing, and integration testing.
5. The satellite shall provide an interface for reading IMU data (data from gyroscope, accelerometer, and magnetometer) so that it can be used as input to attitude control algorithms.
> Verification/test: Code peer reviews, unit testing, and integration testing.
6. The satellite shall provide an interface with the RF module for receiving commands, passing telemetry data, and image data.
> Verification/test: Code peer reviews, unit testing, and integration testing.
7. The satellite shall provide an interface for communicating hardware faults to each of the subsystem algorithms (GNC, vision, ops) so the algorithm can recover from these faults.
> Verification/test: Fault injection and response verification.
#### Hardware
1. All developed PCBs and additional hardware shall designed so that they can integrate with the CubeSat chassis and meet all dimension requirements.
> Verification/test: Inspection and measurement.
2. Satellite should follow a fault-tolerant design and have backup hardware in case of critical component failures. Details of possible faults will be provided as the design progresses.
> Verification/test: Fault injection and verification of proper response.
3. All satellite components shall able to endure the temperature range of -40°C to +80°C.
> Verification/test: Testing will be handled by mechanical team. Should ensure that all selected components can operate at the given temperature.
4. All satellite components and hardware shall be chosen and designed in a way that it can endure the radiation ranges it will experience in space.
> Verification/test: Radiation testing will be done on the satellite or design will largely rely on PyCubed satellite which is already spec’d and tested for radiation exposure.
5. All satellite hardware shall be properly grounded to ensure that charges are uniformly distributed across the satellite system.
> Verification/test: Continuity probing will be done on all chassis hardware and PCBs ground planes to ensure that uniform grounding is taking place.
6. The satellite shall have solar panels on each external face to ensure that power can be sourced in any orientation.
> Verification/test: Inspection and testing of proper connection between solar panels and the battery.
7. The satellite shall have onboard non-volatile memory to store telemetry data, compressed images, and other critical data that must be preserved in case of a hardware fault.
> Verification/test: Testing the read/write capabilities of the non-volatile storage, recovery from data corruption, and ability to handle sudden power failures.
8. The PCB shall include three inhibit switches for disconnecting power to the system so that satellite function does not interfere with launch comms.
> Verification/test: Simulate test that ensures inhibit switches are only activated when released from the deployment tube.

### Simulation and GNC
#### Sensors
1. System shall have a vision subsystem which outputs position estimates in units of latitude / longitude along with a noise model
> Verification/test: Test vision subsystem on a simulation setup that contains test images and compare its performance with known ground truth values of the test images.
2. System shall use combination of sensors to determine attitude and orbit  
> Verification/test: 
3. System shall have 3 orthogonal magnetometers, each with an accuracy range of 0.5deg to 3 deg, maximum bias less than 1000 nanoTesla and random noise variance less than 100 nanoTesla 
> Verification/test:  Verification should be performed by the manufacturer and they should provide a certificate of verification. Review the details of the certificate to ensure it meets our requirements. 
4. System shall have 3 orthogonal gyroscopes, each with bias instability < 0.006 deg/√s^3 and angular random walk (ARW) < 0.5 deg/√s
> Verification/test:  Verification should be performed by the manufacturer and they should provide a certificate of verification. Review the details of the certificate to ensure it meets our requirements. 
5. System shall have 3 orthogonal accelerometers, each with bias instability of 3 mu g and velocity random walk (VRW) of 0.02 m/s/√s
> Verification/test:  Verification should be performed by the manufacturer and they should provide a certificate of verification. Review the details of the certificate to ensure it meets our requirements. 
6. System shall have 6 sun sensors, with 1 sensor along each face with a 0.1 degree accuracy
> Verification/test:  Verification should be performed by the manufacturer and they should provide a certificate of verification. Review the details of the certificate to ensure it meets our requirements. 

#### Actuators

1. System shall have 3 magnetorquers having a dipole magnetic moment strength of minimum 0.5 Am^2.
>Verification/test:
Verify in datasheet. Work with Avionics to conduct a testing under controlled environment by increasing the current flowing through the magnetorquer to its nominal operating level, as specified in the data sheet and recording the magnetic field measurements from a magnetometer placed at a known distance.
2. The magnetic moment error of command value on each axis for operating temperature conditions shall be less than 5 %.
>Verification/test:
Verify in datasheet.
Work with avionics team to conduct Sweep test for the component. Gradually change the temperature within the controlled environment to simulate the full range of operating temperatures that the magnetorquer will experience during its mission. This would include both high and low temperature extremes. Calculate the magnetic moment error by comparing the measured magnetic moment to the baseline measurement at the reference temperature.

#### Attitude Control Algorithm
1. The control algorithm shall stabilize tumbling within the predetermined, acceptable max duration(48 hours).
> Verification/test
SIL testing: Evaluate in simulation for cubesat tumbling mode.
HIL testing: Attitude control experiments on a Helmholtz Cage based test bed
2. The control algorithm shall be capable of controlling the cubesat to meet the mission Level 1 requirement of attaining residual angular velocity of at most 3 degrees/sec post detumbling and maintaining it throughout operation.
> Verification/test
SIL testing-Evaluate scenarios for all control modes and ensure that the control algorithm is able to meet the objectives.
HIL testing-Attitude control experiments on a Helmholtz Cage based test bed- a triaxial magnetic field simulator, housing a rotational stand with air bearing in its center. 
3. The control algorithm shall have several control modes with carefully designed mode transition strategies to ensure safe and stable satellite operation.
> Verification/test
SIL testing-Evaluate multiple scenarios in simulation for control mode transitions and validate if the behavior is safe and stable.
HIL testing- Attitude control experiments where different modes are created: detumbling control mode, pointing control mode. Validate the behavior of the system. Check for transient behaviors.
Regression testing

#### Simulation

1. The simulator shall simulate the dynamics of 6 degrees of freedom (DOF) rigid body, which includes the translational orbital dynamics and the attitude dynamics, given an input set of dynamic parameters (mass, moment of inertia, orbital parameters) and allow forward propagation of trajectories in time.
> Verification/test: The simulation results will be tested against existing off-the-shelf simulators. 
2. The simulator shall be able to simulate perturbing forces affecting a rigid body in Low-Earth Orbit (LEO), which includes the Earth oblateness effects (J2), the atmospheric drag, the solar radiation pressure and Earth’s magnetic field , with high-fidelity (within some predefined accuracy).
> Verification/test: The simulation results will be tested against existing off-the-shelf simulators. 
3. The simulator shall provide parameterized sensor and actuator models replicating the actual on-board hardware behavior, including also the output of the vision system.
> Verification/Test: Real data samples will be collected from the sensors and actuators and will be used to calibrate the parameterized models.
4. The simulator shall have the ability to conduct randomized simulations (Monte-Carlo) and perform sensitivity analysis over given test cases and save data in a predefined file format.
> Verification/test: Perform unit and integration testing for all features.
5. The simulator shall provide a well-defined software interface with minimal set-up for the estimation and control subsystem
> Verification/test: Perform unit testing.
6. The simulator shall provide a visual interface displaying the model of the satellite under the effects of its dynamics. TBD
> Verification/test: Perform unit testing.

#### Attitude determination Algorithm
1. Estimator shall be capable of processing data from sun, magnetometer, inertial sensor, earth sensor, and star tracker sources asynchronously and provide reliable estimates
> Verification/test: Simulation set up with inputs from actual sensors. 

2. Attitude Estimator shall operate at frequency sufficient for accurate attitude control.
> Verification/test: Integrate with attitude control and test on simulation 

3. Attitude estimator shall be capable of being calibrated with sensor noise model to precisely determine attitude.
> Verification/test: Test on simulation with sensors integrated and compare with actual ground truth.

4. Attitude estimator shall achieve accuracy within +-15 degrees for all axis over the mission duration 
>  Verification/test : Test on simulation and compare with ground truth 

#### Orbit determination Algorithm
1. Orbit Estimator shall use vision input and convert to ECI coordinate system 
> Verification/test : Test on vision input and compare with ground truth in desired coordinate reference 

2. Orbit estimator shall operate at frequency sufficient for taking vision updates and desired orbit determination 
> Verification/test : Test on simulation integrated with vision input 

3. Orbit estimator shall achieve precision within 3 standard deviations for all axis
> Verification/test : Test on simulation and compare with ground truth

#### Flight Software
1. System shall meet hard deadlines and compute requirements for individual subsystems
2. System shall be fail safe during all stages and recover to stable state
3. System shall be modularized to increase reusability and independent of each other


### Ops and Ground Station
1.1 All RF transmissions will comply with CDS 2.4.2, following all US radio license agreements.
> Verification: RF transmission operating bands and antenna power would be limited to bands permitted by the operators’ licenses. Transmission from the satellite would only be initialized when the satellite is over the continental US.

1.2 CubeSat shall comply with CDS 2.4.6 ensuring that private entities (non-U.S. Government) under the jurisdiction or control of the United States who propose to operate a remote sensing space system (satellite), such as a visual imager, may need to have a remote sensing license as required by U.S. law.
> Verification: NOAA CRSRA will first be consulted to determine whether the use case of our CubeSat requires a remote sensing license, then any required licenses will be obtained after submitting an application.

1.3 All Ops operators will obtain proper licensing to transmit on needed frequencies as per CDS 2.4.1.
> Verification: All Ops Team members will have at least a HAM radio technician license as per the FCC ULS database.

1.4 CubeSat radio operators will align with the IARU to coordinate radio frequencies of operation as per CDS 2.4.1.1.
> Verification: A frequency coordination request for the CubeSat will be submitted to the IARU.

1.5 Satellite should comply with CDS 2.3.7, requiring 3 independent RF inhibits prohibiting inadvertent RF transmission.
> Verification: Visual inspection and testing will be conducted to ensure the inhibits are present and functional.

1.6 CubeSats shall not generate or transmit a signal earlier than 45 minutes after on-orbit deployment as per CDS 2.4.5.
> Verification: RF transmission from satellite would only be enabled 45 minutes after on-orbit deployment via command from the ground station.

1.7 Per CDS 2.3.2.4, if the CubeSat deployment switch toggles from the actuated state and back, the satellite shall reset to a pre-launch state, including reset of transmission and deployable timers.
> Verification: The satellite controller will be monitored during deployment switch testing to ensure that the satellite resets to a pre-launch state when the switch is toggled back from the actuated state.

1.8 Effective radio transmissions shall be achievable within battery size limits as referred to in CDS 2.1.5.
> Verification: RF transmission from the satellite on battery power will be tested to ensure sufficient power output under different battery charge levels.

1.9 Stowed antenna should comply with CDS 2.2.1.1, fitting within the 10cm space allotment.
> Verification: Visual inspection will be conducted to ensure the stowed antenna is within the 10cm space allotment.

1.10 Per CDS 2.2.4, deployables shall be constrained by the CubeSat, not the dispenser.
> Verification: CubeSat deployment testing that does not include the dispenser ensures that deployables do not depend on the dispenser for deployment, and testing that do include the dispenser ensures that the dispenser does not hinder deployables from deploying.

1.11 Per CDS 2.1.1, all parts shall remain attached to the CubeSats during launch, ejection and operation.
> Verification: Mechanical tests will be conducted to ensure that parts and their attachments withstand forces expected during launch, ejection, and operation.

1.12 Per CDS 2.4.4, all deployables such as booms, antennas, and solar panels shall wait to deploy a minimum of 30 minutes after the CubeSat's deployment switch(es) are activated during dispenser ejection.
> Verification: Visual inspection and power monitoring during testing deployment ensures that deployables are not deployed within 30 minutes of deployment switch activation.

1.13 Per CDS 2.1.7.1 CubeSats materials shall have a Total Mass Loss (TML) of less than or equal to 1.0 %.
> Verification: The mass of the CubeSat before and after being stored in a vacuum chamber (e.g. ASTM E595 test) are measured and compared to investigate mass loss caused by outgassing in vacuum.

1.14 All CubeSat communications systems shall pass the vibration, shock, thermal, and visual inspection tests as outlined in section 3 of the CDS, or in GSFC-STD-7000A and SMC-S-016, or in the specifications provided by the launch provider.
> Verification: Tests will be conducted on the CubeSat according to the specified documents.

2.1 Power levels and Link Budget should be sufficient for a 450-700 km altitude sun-synchronous orbit.
> Verification: RF communication between the satellite and ground station would be tested on Earth with attenuation to ensure sufficient power levels and Link Budget for the defined range.

6.1 An image transmission protocol capable of conveying at least VGA (640x480) resolution images would be defined.
> Verification: The image transmission protocol would be evaluated on Earth between the satellite and ground station. Images would be transmitted with added attenuation interference and distortion to simulate a lossier space environment. Received images would be compared to a reference image to evaluate protocol robustness.

6.2 A general communication protocol would be defined for two-way operational commands, heartbeat, telemetry to and from the CubeSat.
> Verification: The general communication protocol for transceiving commands, command responses, telemetry, and heartbeat would be evaluated on Earth between the satellite and ground station. The protocol would be tested in lossier environments to evaluate its robustness.



### Vision
#### Camera
1. The camera system shall be optimized for capturing images between 450-700 km altitude.
> Verification/test: Simulate the space environment and lighting conditions expected between 450-700 km altitude. Capture images and assess their clarity, focus, and overall quality.
2. The camera system, in collaboration with the onboard ML model, shall support attitude determination with errors less than 15 degrees, and orbit determination with errors less than 50 kilometers.
> Verification/test: Use a star tracker or another high-precision attitude determination system as a reference. Use simulated imagery with known landmarks and process these images with the onboard ML model to determine the spacecraft's attitude and orbit. Compare the attitude and orbit determined by the vision system to the reference to ensure errors are within 15 degrees and 50 kilometers.
3. The camera shall be capture multi-spectral images (Need to check the hardware).
> Verification/test: Capture images using the camera system and verify that it can capture image in different wavelengths.
4. The camera shall capture images with a minimum resolution of VGA (640x480), but higher resolution is preferred (Need to check the hardware).
> Verification/test: Capture images using the camera system and verify that the resolution is at least VGA (640x480).
5. The camera system shall have an onboard image compression capability to reduce the downlink bandwidth requirement.
> Verification/test: Capture multiple images in quick succession without downlinking. Ensure the system stores them without loss or corruption by then downlinking and verifying their integrity.
6. The camera system shall feature a buffer or storage system to temporarily hold captured images before they are downlinked. (Give flexibility in when to downlink, in case of interruptions or priorities in communication)
> Verification/test: Capture multiple images in quick succession without downlinking. Ensure the system stores them without loss or corruption by then downlinking and verifying their integrity.
7. The camera system shall be optimized for Earth observation, considering factors like focal length, sensor sensitivity, and field of view.
> Verification/test: Simulate an Earth-like test environment, and assess the camera's focal length, sensor sensitivity, and field of view. Capture images and ensure they meet the desired quality and specifications, and compare image quality with existing Earth-image datasets at similar orbit conditions.

#### ML model
1. The machine learning model inference time shall not exceed the time of the GPU uptime, shall account for GPU launch overhead, and shall account for slack room in device degradation in the expected lifetime.
> Verification/test: profile machine learning inference time on the corresponding GPU type.
2. The size of the model shall fit within the given memory system.
> Verification/test: profile size of the model
3. The machine learning model shall output localization data in a format processible by the GNC team.
4. The system shall have a confidence value for the output.
> Verification/tests for 3-6: testable and simulated during training and testing
5. The system shall output landmark classification result from input image
> Verification/tests: pipe sample output to GNC team to verify the format of the output.

#### Input links/data pre-processing
6. The system shall be able to identify earth-facing images to feed to the landmark inference model.
> Verification/test: software test with arbitrary sets of images to test the selection algorithm.
7. The system shall process raw input images with adjustments on exposure, brightness, sharpness etc....(when required)
> Verification/test: Simulate various different possible condition for input images. Feed into the system and test the performance of the ML model with and without filters, and test the performance of the ML model.
8. The system shall transmit raw input image onto the GPU
> Verification/test: deploy the ML model on device, verify that 1) the model has access to the image on GPU, 2) the communication/launch overhead time on GPU.
9. The system shall control input image rate into the ML model inference, e.g.: if the power can support 6X (where x is int) inference, at what ratios should we feed the next set of six images for inference?
> Possible verification/test: test with different range of input rate and measure the model performance to find the best rate. The challenge is to have input images that emulate that scenario.

