**Here are some math functions you can use**

Here is the function for shifting a stick input to make it driver oriented:


```Java
    public static Point shift(Point p, double shiftAngle){
        double rawX = p.x;
        double rawY = p.y;
        double x = (rawX * Math.cos(Math.toRadians(shiftAngle))) - (rawY * Math.sin(Math.toRadians(shiftAngle)));
        double y = (rawX * Math.sin(Math.toRadians(shiftAngle))) + (rawY * Math.cos(Math.toRadians(shiftAngle)))
        return new Point(x, y);
   }
```
Here is the function for exponentifying things with the absolute value or something:

```Java
    public static double pow(double value, double exponent) {
        if(value == 0) return 0;
        else return Math.pow(abs(value), exponent) * (value / abs(value));
    }
```

Here are the functions for converting between ticks and centimeters:

```Java
    public static double centimeters2Ticks(double c){
        return (0.118 * Math.pow(c, 2)) + (3.66 * c) + 7;
    }

    public static double ticks2Centimeters(double ticks){
        double rootTerm = 4 * 0.118 * (7 - ticks);
        if (rootTerm < 0) return 0;

        double numer = sqrt(Math.pow(3.66, 2) - rootTerm);
        double denom = 2 * 0.118;
        double answ1 = (-3.66 + numer) / denom;
        double answ2 = (-3.66 - numer) / denom;
        return (answ1 > 0) ? answ1 : answ2;
   }

```
Here are the functions for converting between ticks and inches:
```Java
    public static double convertInches2Ticks(double ticks){
        return (ticks - 4.38) / 0.0207;
    }

    public static double convertTicks2Inches(double inches){
        return (0.0207 * inches) + 4.38;
    }
```
Here is a function for finding the closest angle to the one you are at:

```Java
    public static double closestAngle(double targetAngle, double currentAngle) {
        double simpleTargetDelta = floorMod(Math.round((360 - targetAngle) + currentAngle), 360);
        double alternateTargetDelta = -1 * (360 - simpleTargetDelta);
        return StrictMath.abs(simpleTargetDelta) <= StrictMath.abs(alternateTargetDelta) ? currentAngle - simpleTargetDelta : currentAngle - alternateTargetDelta;
    }
```