## Goals for dealing with Robot Config
1. Single place to have all the config strings
2. Hardware and Utility classes and modules deal with Objects not hardware map and Strings
3. Isolate Config specifics to OpMode

## Proposal
Using the Drive classes and OpMode as an example.

The "Config" class
* Named the same as OpMode class with "Config" on the end
* public / protected fields (no setters or getters)
* constructor takes HardwareMap
* constructor sets the class level fields (this is the only place the config strings appear)

```
public class XDriveTeleOpConfig {
    ImuEx imu;
    DcMotorEx frontLeft;
    DcMotorEx frontRight;
    DcMotorEx backLeft;
    DcMotorEx backRight;

    public XDriveTeleOpConfig(HardwareMap hwMap) {
        frontLeft = (DcMotorEx) hwMap.dcMotor.get("left");
        frontRight = (DcMotorEx) hwMap.dcMotor.get("front");
        backLeft = (DcMotorEx) hwMap.dcMotor.get("back");
        backRight = (DcMotorEx) hwMap.dcMotor.get("right");

        imu = new ImuEx(hwMap.get(IMU.class, "imu"));
    }
}
```

The "OpMode"
* Named specifically for what you are doing and ends in "TeleOp" or "Auto"
* Creates the specific config object for this opmode
* Access fields directly in Config class to create hardware / utility classes

```
    public void init() {
        XDriveTeleOpConfig config = new XDriveTeleOpConfig(hardwareMap);
        drive = new MecanumDrive(config.frontLeft, config.frontRight, config.backLeft, config.backRight);
        imu = config.imu;
    }
```