To make a state machine you need to start with a declaration at the top of your TeleOp which looks like this:

`
    enum States {
        UP, MIDDLE, DOWN
    }
`

Then right after that you need to set a starting state:

`
States currentState = State.UP;
`

Then you need to write something to switch states:

`
if (changeStates) {
    currentState = States.DOWN        
            }
`

For the last part in TeleOp you need to call the States in whatever class you are using them for, here we're calling it arm:

```
switch (currentSlideState) {
       case UP:
           arm.goUp();
           break;

       case MIDDLE:
           arm.goMiddle();
           break;

       case DOWN:
           arm.goDown();
           break;
}
```

Then all you have to do make `goUp()`, `goDown()` and `goMiddle()` functions within arm.


