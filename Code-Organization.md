## Packages (under TeamCode)
<img width="300" alt="code-organization" src="https://github.com/Reedy-Creek-Robotics/BionicBulldogs-2023/assets/554358/8f0cedce-fd85-4223-b3e7-502704535ce7">

### Explanation
- **coach**: separate area for coach to post examples to teach the team
- **modules**: all of the different modules that are on the robot
  - **drive**: all classes and utils related to the drive train
  - **hardware**: classes for extending basic hardware or drivers (ex: ImuEx wrapper)
  - **robot**: classes for components we create (ex: claw, intake, etc)
- **opmode**: opmodes (auto and teleop) and configs only
  - **teleop**: TeleOp Op Modes and Config
  - **auto**: Autonomous Op Modes and Config
- **roadrunner**: roadrunner quick start classes
- **utils**: general utilities that can be used everywhere