## Overview
We want to take an object oriented approach to make the code more modular, easier to test, easier to reuse.  For each Robot Component (Claw, Drivetrain, Outtake, Slides) we want to create a sub class that is as small as possible and does only what it needs.  Additionally, each component should handle adding its own Telemetry but let calling classes decide when to update that telemetry.

## Example - Drive Train

## Example - Claw
```
public class Class {
    public Claw(Servo top, Servo side, Telemetry telemetry) {}
    
    public void openTop() {}

    public void openSide() {}

    public void closeTop() {}

    public void closeSide() {}
}
```
