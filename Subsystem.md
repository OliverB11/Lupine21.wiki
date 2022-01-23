**Here is the code for a basic servo subsystem, here we are calling it an arm:**

```
public class ScoringMechanism {

//Declarations
    public Servo arm;
    public ElapsedTime autoTimer = new ElapsedTime();

//Code to run when the class is initialized
    public ScoringMechanism() {
        //Hardware map all servos and motors
        arm = hardwareMap.get(DcMotor.class, "arm");
    }

//Functions
    public void up() {
        if(time.seconds() > 0 && time.seconds() < .1){
            arm.setPosition(1)
        }
    }


    public void middle() {
        if(time.seconds() > 0 && time.seconds() < .1){
            arm.setPosition(.5)
        }
    }

    public void down() {
        if(time.seconds() > 0 && time.seconds() < .1){
            arm.setPosition(0)
        }
    }


    public void autoUp() {
        autoTimer.reset();
        arm.setPosition(1)
    }


    public void autoMiddle() {
        autoTimer.reset();
        arm.setPosition(0.5)
    }

    public void autoDown() {
        autoTimer.reset();
        arm.setPosition(0)
    }
}
```
