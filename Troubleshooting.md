## Auto

**Robot spins around in circles instead of following directions**

Check axesOrder under IMU class in getAngle() method

**Robot does not turn, only drives and strafes**

idk

## TeleOp

** `IndexOutOfBoundsException` Error**

**Driver oriented steering causes robot to drive regularly when facing forward but inverted when facing to the side**

Change the gyro rawAngle()'s output to 360 - getAngle()

**Driver Oriented Steering is wonky**

Check axesOrder under IMU class in getAngle() method

**Robot jumps around and switches directions rapidly**

I have no idea

## Other

**Robot spins in a circle when turned on**

In the gyro class set rawAngle()'s return statement to IMU.getAngle() +/- whatever the degree of the turn is

**`NullPointerException` Error**

Check to see if you call a variable that has not been assigned to a value

**Any error when compiling regarding Gradle**

Click the elephant button in the top right of Android Studio

**`Unknown host 'repo.maven.apache.org: nodename nor servname provided, or not known'. You may need to adjust the proxy settings in Gradle` Error**

I don't know

**`Could not resolve all files for configuration ':FtcDashboard:detachedConfiguration3'` Error**

In the build.gradle file change node version to the most recent version and add the line `distBaseUrl = "https://nodejs.org/dist"`



**`A problem occurred evaluating project ':FtcDashboard'.`**
> Failed to apply plugin 'com.android.internal.library'.
   > Android Gradle plugin requires Java 11 to run. You are currently using Java 1.8.
     You can try some of the following options:
       - changing the IDE settings.
       - changing the JAVA_HOME environment variable.
       - changing `org.gradle.java.home` in `gradle.properties`.

Unsure as to what causes it or how to fix it






