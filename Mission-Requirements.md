## Level 1
1. The spacecraft shall conform fully to the latest version of the 1U CubeSat Design Specification.
2. The spacecraft shall be capable of operating in a 450-700 km altitude sun-synchronous orbit.
3. The spacecraft shall be capable of detumbling to a residual angular velocity of at most 3 degrees/sec.
4. The spacecraft shall demonstrate attitude determination errors less than 15 degrees.
5. The spacecraft shall demonstrate orbit determination errors less than 50 kilometers.
6. The spacecraft shall downlink at least one image of the Earth in at least VGA (640x480) resolution.

## Level 2

### Mechanical
1. Requirement
> Verification/test
2. Requirement
> Verification/test

### Avionics
1. Requirement
> Verification/test
2. Requirement
> Verification/test

### Simulation and GNC
1. Requirement
> Verification/test
2. Requirement
> Verification/test

### Ops and Groundstation
1. Satellite should comply with CDS 2.3.7, requiring 3 independent RF inhibits prohibiting inadvertent RF transmission.
> Verification/test
2. Stowed antenna should comply with CDS 2.2.1.1, fitting within the 10cm space allotment.
> Verification/test
3. All Ops operators will obtain proper licensing to transmit on needed frequencies (CDN 2.4.1).
    * All ops team members need at least a HAM radio technician license.
4. All RF transmissions will comply with CDN 2.4.2, following all US radio license agreements.
> TODO
5. CubeSats shall not generate or transmit a signal earlier than 45 minutes after on-orbit deployment (CDN 2.4.5).
    * Transmit command from ground station to disable RF inhibit on the satellite
6. Power levels and Link Budget should be sufficient for a 450-700 km altitude sun-synchronous orbit.
> TODO
7. Define an image-transmission protocol capable of conveying at least VGA (640x480) resolution images.
    * Receive images with added attenuation, interference, and distortion to simulate lossier space environment
    * Transmit images from satellite hardware to ground station
    * Compare accuracy of received images to reference image
8. Define a general communication protocol for two-way operational commands, heartbeat, telemetry to and from the cubesat.
    * Transmit commands from ground station to satellite hardware
    * Receive telemetry, heartbeat, and command responses at ground station from satellite hardware
    * Receive telemetry, heartbeat, and command responses in lossier environment

### Vision
1. Requirement
> Verification/test
2. Requirement
> Verification/test