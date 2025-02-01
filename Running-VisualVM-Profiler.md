# Install

* Download [VisualVM](https://visualvm.github.io/download.html) (zip file)
* Install into ~/wpilib/visualvm (i.e. `C:\Users\Public\wpilib\visualvm` or `/Users/<username>/wpilib/visualvm`)

# Running VisualVM

* Launch it with the command:

`C:\Users\Public\wpilib\visualvm\bin\visualvm --jdkhome "C:\Users\Public]wpilib\2025\jdk"`

# Profiling the Simluator

This is easy - just launch the simulator, and in VisualVM it will show up in the list and you can profile from there.

# Profiling on the Robot

* See the instructions about modifying your `build.gradle` [here](https://docs.wpilib.org/en/stable/docs/software/advanced-gradlerio/profiling-with-visualvm.html).
