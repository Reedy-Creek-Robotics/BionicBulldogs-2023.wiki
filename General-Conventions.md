## Linear OpMode vs OpMode
**For TeleOp use OpMode, For Auto use Linear OpMode**

Reasons
* Using OpMode in TeleOp lets us treat the bot like a game loop with functions that run each cycle
* OpMode nicely separates initialization logic from loop logic
* Auto does not usually have a loop so LinearOpMode makes more sense