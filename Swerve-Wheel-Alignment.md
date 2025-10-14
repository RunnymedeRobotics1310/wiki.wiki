# WIP
### Aligning Swerve Wheels

1. Power off the robot.
2. Align the wheels so that the bevel gears face towards the right side of the robot.
3. Use a flat piece of metal (High Tech Alignment Tool) to square the wheels.
4. Power on the robot, plug into the rio, and open Phoenix Tuner X.
5. Click on the absolute encoder and read the 'absolute position'.
6. In `SwerveConstants`, find the corresponding `ModuleConfig`.
7. Set the `absoluteEncoderOffset` to the value above.
8. Deploy.