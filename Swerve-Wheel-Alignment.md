# WIP
### Aligning Swerve Wheels

1. Power off the robot.
2. Align the wheels so that the bevel gears face towards the right side of the robot.
<img width="1247" height="1662" alt="bevelGear" src="https://github.com/user-attachments/assets/7cd7134d-f82d-4aaa-a7a9-111b3fabe2fa" />

3. Use a flat piece of metal (High Tech Alignment Tool) to square the wheels.
![align](https://github.com/user-attachments/assets/980e85bb-5197-44f1-8365-9fe0080694d1)

4. Power on the robot, plug into the rio, and open Phoenix Tuner X.
5. Click on the absolute encoder and read the 'absolute position'.
![phoenixtunerx](https://github.com/user-attachments/assets/0ad14011-1e49-440c-b1e6-fbfdf906ffa5)

6. In `SwerveConstants`, find the corresponding `ModuleConfig`.
7. Set the `absoluteEncoderOffset` to the value above.
8. Deploy.