
## Introduction

This tutorial shows FTC Blocks programmers how to use Timers.  If you're in a hurry (<i>no time</i>), skip to the [examples below](#timer-examples).

<p>Java programmers may benefit from learning here how FTC timers work.

## Why not Sleep?

Many new Blocks programmers use the Sleep command (MyOpMode.sleep) as their only control of time.

<p align="center">[[/images/Timers-in-FTC-Blocks/0100-Sleep.png|Sleep]]<p>

This is a very basic and common use of timed action in a linear OpMode used for Autonomous.  It tells the robot to process **no new instructions** for the specified duration.

But what if other activities need to happen while that motor runs?  In Autonomous, for example, you might need to collect sensor data while the robot moves forward for 3 seconds.  In TeleOp, you might need to continue driving with gamepads while a CR servo rotates for 2 seconds.  The Sleep command will not allow this; "no new instructions".

Timers provide a more flexible solution.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## Timer Menu

In FTC Blocks, timer commands are found in the menu at the left side, under Utilities, Time, ElapsedTime.

<p align="center">[[/images/Timers-in-FTC-Blocks/0110-Time-Menu.png|]]<p>

In general you will create your own timer, then use pre-made commands or <u>methods</u> to access the contents of that timer.  This is not as simple as 'look at the clock' in real life.  There are more steps, based on the structure and protections of Object-Oriented Programming (OOP).  Java is an OOP language, and Blocks is based on Java.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## Create a Timer

The first step is to create a new Variable, called "myTimer" (or any other name that suits its purpose in your OpMode).

<p align="center">[[/images/Timers-in-FTC-Blocks/0115-create-variable.png|]]<p>

But "myTimer" will not be an ordinary variable that stores a number, or text, or Boolean value.

From the Variables menu, and from the ElapsedTime menu, create this Blocks command:

<p align="center">[[/images/Timers-in-FTC-Blocks/0120-set-myTimer.png|]]<p>

Now "myTimer" is a timer <u>object</u>, which you can think of as "My New Stopwatch" (although Blocks timers don't actually stop).

> **Programming note:** In Java, an Object is an <u>instance</u> or example of a Class.  FTC Blocks provides a class called ElapsedTime.  A class can contain variables and methods (commands).  Your new timer is an instance of that Java class, inheriting its characteristics.

This is not the usual Blocks "Set" command.  Instead of assigning a number to a variable, this Block creates or <u>instantiates</u> a new object called myTimer.  The Java keyword <u>new</u> causes myTimer to be created as an instance of the class ElapsedTime.

The default unit of reporting time is Seconds, for a timer created with the simple Block shown above.  An option for Milliseconds is discussed far below.

A new timer begins running as soon as it's created, even in the Initialize section, starting with the current time on the **system clock**.  However you will probably **not** rely on that starting time value, because you will use the timer later in your OpMode when the system time has changed.  Pressing the DS phone's Start button at the beginning of Autonomous or TeleOp does <u>not</u> restart your timer.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## Initialize a Timer

Consider the point where your OpMode is ready to use myTimer, probably someplace after 'waitForStart'.  As a programmer you don't know in advance how much time has passed, so you should set the time value of myTimer to a definite fresh starting point.  That starting point will again be the current time on the **system clock**.

<p align="center">[[/images/Timers-in-FTC-Blocks/0130-reset-myTimer.png|]]<p>

This Block uses a method called **"reset"**, from the class called ElapsedTime.  It resets your timer to the current system time; it will start counting immediately and keep running.  **Timers don't stop**; all you can do is read their changing time value at a single instant.

Note: this tutorial will reserve the term <i>clock</i> to mean only the high-level system clock that runs on the RC phone or Control Hub, independent of the FTC apps and OpMode.  It cannot be reset by the OpMode.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## What Time is It?

It is important to understand that "myTimer" is the **<u>name</u>** of the timer or stopwatch, **<u>not the time value itself</u>**.  The Block is purple like other Variables, but trying to read "myTimer" as a number will not give you the time.

Instead you must use a built-in <u>method</u> or command, to <u>get</u> or retrieve the contents of myTimer.  Here is the simplest way.

<p align="center">[[/images/Timers-in-FTC-Blocks/0140-set-currentTime.png|]]<p>

The green Block uses an **Elapsed Time** method named "Time"; you can consider it as "Get A Timer's Current Elapsed Time Value".  **<u>Elapsed time</u> means the time that has passed since the timer was created or last reset, whichever was later.**  You might prefer to ignore the system time and think of timers as counting **from zero**.  That outlook or model does work, but keep in mind the actual process is to subtract the starting system time from the current system time.  This tutorial will often refer to elapsed time as simply "time".

We can read the above Blocks from right to left.  From myTimer, the "Time" method gets the time value and passes, or <u>returns</u>, the calculated Elapsed Time to the left.  On the left could be a variable to hold that number, or it could be another Block that accepts number input.

The units will be Seconds or Milliseconds, based on how the timer was created.

Here the variable "currentTime" receives and holds the number of seconds (or milliseconds) that myTimer has been running, effectively starting from zero as noted above.  Finally you have the number you want, but remember that this number is **fixed**, not changing.  It was the time value at the exact moment you checked myTimer.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## Telemetry

New programmers often try to store or display time values directly from myTimer.  Again, this doesn't work; myTimer is just the <u>name</u> of your timer object.

<p align="center">[[/images/Timers-in-FTC-Blocks/0150-Telemetry-wrong.png|]]<p>

Here is a basic, correct way to display the current elapsed-time value in your timer.
 
<p align="center">[[/images/Timers-in-FTC-Blocks/0160-Telemetry-basic.png|]]<p>

You may find that a constantly changing time value causes programming or calculation problems.  You could store the time value once, then use it various places.

<p align="center">[[/images/Timers-in-FTC-Blocks/0170-Telemetry-saved.png|]]<p>

Here the Telemetry Block builds a message showing the variable currentTime, containing a value retrieved from your timer.  Although its value may be updating constantly in a Repeat loop, currentTime is not actually the running stopwatch.  Again, keep in mind that the variable holds a **fixed, saved value**.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

Telemetry can give a **final time report** from variables that recorded the duration of actions or time between actions.  When developing new Autonomous OpModes, this tool can help you optimize performance and identify wasted time.

<p align="center">[[/images/Timers-in-FTC-Blocks/0820-options-Telemetry3.png|]]<p>

Telemetry can be used inside a Repeat loop to monitor changing time values, as shown in several Examples below.  Telemetry can also be used **after** a loop to give a final time report, from variables that recorded times **inside** the loop.

When testing your OpMode, make sure the final Telemetry message **stays on the screen** long enough to read it.  If this is not possible, or you are studying a sequence of very close events, consider the <u>logging</u> option described far below.

> **Programming tip:** Consider the user.  Telemetry can display timer values in units of Seconds or Milliseconds, but always with its native Nanosecond accuracy.  The extra 5 to 9 digits make it hard to interpret the data on the DS screen.  Use the 'roundDecimal' Block from the Miscellaneous menu and choose a suitable rounding level such as 1 or 2 decimals for Seconds, or zero decimals for Milliseconds.
> <p align="center">[[/images/Timers-in-FTC-Blocks/0830-options-rounding.png|]]<p>
> The 'round' Block from the Math menu is a suitable alternate for Milliseconds.
 &nbsp;<p>

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## Timer Examples

Here are five common uses of timers in FTC:

1. [Loop until a time limit is reached](#1-loop-for-time).  Think of this as an <b>alarm clock</b>.<br>
2. [Measure the length of time](#2-measure-duration-of-action) until an action occurs or stops.  Think of this as a <b>stopwatch</b>.<br>
3. [Safety timeout](#3-safety-timeout).  Don't get stuck in a loop!<br>
4. [Match timer](#4-match-timer) or countdown timer.<br>
5. [Device timer in TeleOp](#5-device-timer-in-teleop).


More advanced applications are mentioned at the end of this tutorial.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## 1. Loop for Time

This is the most common use.  In the shortest version, create and start the timer immediately before use.

<p align="center">[[/images/Timers-in-FTC-Blocks/0210-Example-1-loop-short.png|]]<p>

In the more formal recommended version, create the timer in the Initialize section of your OpMode (before waitForStart).  Then reset the timer before each use.  This example also shows the Telemetry command.

<p align="center">[[/images/Timers-in-FTC-Blocks/0230-Example-1-loop-Telemetry.png|]]<p>

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## 2. Measure Duration of Action

Create the 'stopwatch' timer in the Initialize section, then **reset** that timer when a robot action begins. When the robot action is finished (not based on time), store the elapsed-time value in a Variable.  Here is a simple Autonomous example.

<p align="center">[[/images/Timers-in-FTC-Blocks/0310-Example-2-duration.png|]]<p>

Again, **timers don't stop**; all you can do is read the time value at one moment.  Here the stored post-action timer value is displayed immediately as Telemetry.  For testing only, a long Sleep command can keep your Telemetry on the DS screen, before the OpMode ends.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## 3. Safety Timeout

This is similar to 'Loop for Time', except here the timer is not the **primary basis** for looping, it's the **last resort**.  Reaching the time limit typically means the loop **did not achieve** its primary goal; it's <i>time</i> to give up and move on.  This can help prevent: motor/servo burnout, mechanism breaking, field damage, or simply wasted time.  <b><i>Action loops should have a safety timeout.</b></i>

Here is a simple example that might be used in Autonomous or an automated section of TeleOp.

<p align="center">[[/images/Timers-in-FTC-Blocks/0410-Example-3-safety-timeout.png|]]<p>

What might cause a timeout?  Sensors failed, unexpected field condition, low battery, robot meets robot, etc.  If the OpMode remains stuck in a Repeat Loop, the timeout can allow the OpMode to continue safely.

As noted by the blue comments, inside the loop you could set a variable indicating the **cause** of exiting the loop.  In this example, the variable is simply a Boolean (true/false) "flag" to indicate whether or not the robot action finished as intended.  This Boolean flag can be used immediately after the Loop to stop the action if needed, and carry out the best next action.  The next action might be to back up, try again, move on with other scoring attempts, re-establish the robot's location, or simply take no action until the end of Autonomous or Endgame.

Test to make sure the safety time limit is **not shorter** than the intended action, under various conditions.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## 4. Match Timer

Your OpMode can monitor the elapsed time since the start of Autonomous or TeleOp, and give warnings or take action accordingly.  It can also can 'lock out' or prevent certain actions until a specific time in TeleOp, to reduce driver error. Example from Rover Ruckus: don't begin the "hang" before Endgame.  Or, from SKYSTONE: don't release the spring-powered Loading Zone extender before Endgame.

<p align="center">[[/images/Timers-in-FTC-Blocks/0450-Example-4-match.png|]]<p>

It's recommended to instantiate a timer in the Initialize section, allowing re-use of that timer with simple Resets at each place needed in the OpMode.  This example does **not** do that, to illustrate that it's optional.

You might prefer to instantiate a timer only where needed.  It makes sense in this example, since a Match Timer will not be used more than once.  You get a Reset for free, saving one line of code.

> **Programming Tip:** Boolean (true/false) Variables can be read directly by IF blocks, as shown in the above example.  The following two Blocks are equivalent.
> <p align="center">[[/images/Timers-in-FTC-Blocks/0460-Example-4-tip-true.png|]]<p>
> Likewise, these two Blocks are equivalent.
> <p align="center">[[/images/Timers-in-FTC-Blocks/0470-Example-4-tip-false.png|]]<p>
> Carefully select the names of your Boolean variables, so your OpModes are simple and easy to read.

<br>

> **Programming Tip:** Similarly, the Logic Compare Block returns a Boolean value.  In the above example, the first IF-DO Blocks could be replaced with:
> <p align="center">[[/images/Timers-in-FTC-Blocks/0480-Example-4-tip-assign.png|]]<p>
> Caution: this replacement is not exactly the same.  It can also assign False, where the original IF-DO did not handle the False scenario.  Programmers must consider these differences.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## 5. Device Timer in TeleOp

For TeleOp, an OpMode typically runs all commands in a single overall Repeat Loop.  How can you run a device for time, within that loop?  Example: when button B pressed, run a CR servo for 2 seconds.

<p align="center">[[/images/Timers-in-FTC-Blocks/0550-Example-5-device.png|]]<p>

The timer here is instantiated with time units or <u>resolution</u> of Milliseconds, rather than the default Seconds.  This affects only the programming and display aspects for convenience; the actual timer accuracy is in Nanoseconds.

Timers can be used in this way also for Autonomous OpModes written in a <u>State Machine</u> style, where an iterative (looping) OpMode progresses sequentially through program steps, or states.

This example also shows how to capture only the first moment of the button being pressed.  The continued pressing of the button is ignored, when the Boolean (true/false) variable CRservoIsRunning is set to True.  After 2 seconds of running, this Boolean "flag" is reset to False, which stops checking the timer and allows a fresh press of button B if desired.

> **Programming tip:** The pressing of a gamepad button lasts for some time: many full cycles of a Repeat Loop.  Programmers should beware of unintended effects of continued pressing.  Without the flag in the above example, the CR servo could run much longer than 2 seconds.

<br>

> **Programming note:** An advanced refinement would **require** button B's release before allowing a restart of the CR servo.  This would protect against a double-activation caused by a very long button press.

&nbsp;<p>

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## Other Timer Blocks

Here are the other timer-related Blocks not yet discussed.  First, above the ElapsedTime menu is the Time menu, containing only one Block.

<p align="center">[[/images/Timers-in-FTC-Blocks/0710-System-nanoTime.png|]]<p>

This returns the system-level time in Nanoseconds, to be used for elapsed-time calculations.  The system timer is a high-level clock that runs independently from the OpMode and the FTC apps, and cannot be reset in the OpMode.  A millisecond is 1/1000 of a second, a microsecond is 1/1000 of a millisecond, and a nanosecond is 1/1000 of a microsecond.

<p align="center">[[/images/Timers-in-FTC-Blocks/0610-Elapsed-start-System-nano.png|]]<p>

From the ElapsedTime menu, the above Block creates a <u>new</u> timer using Seconds, initialized to the input value.  When using the indicated default **system** input, this Block is the same as the common "new ElapsedTime" Block used throughout this tutorial.  In either case, the timer will later return a correct **elapsed time**.  The faint/ghosted default input works the same as the bright purple input from the Time menu above ElapsedTime.

This Block does allow plugging in a different starting time as a raw number in Nanoseconds, but take great care.  This will **not** give a usable elapsed-time result later, since each new run of the OpMode would start at a different time relative to the constantly running system clock.  But the StartTime method shown below would reflect the raw number input.  For example if the input is zero, the start time always shows as zero, and an elapsed-time <u>getter</u> method (e.g. ElapsedTime.Time) returns the current **system clock** time.

<p align="center">[[/images/Timers-in-FTC-Blocks/0620-new-Elapsed-resolution.png|]]<p>

The above Block also creates a <u>new</u> timer, allowing you to specify Seconds or Milliseconds as the unit provided by the new timer.  Most of the examples above use the basic version with a default resolution of Seconds.  Again, this choice affects only programming and display; the actual underlying timer accuracy is in Nanoseconds.  This command starts the timer at the current system time.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

<p align="center">[[/images/Timers-in-FTC-Blocks/0630-Elapsed-StartTime.png|]]<p>

The above Block normally <u>returns</u> or provides this timer's starting time on the <u>system clock</u>.  This is **not** a constantly running time value, it's the saved time value of the timer's instantiation or last Reset.  In other words, it gives the time <u>of the start</u>, not the time <u>since the start</u>. The units will be Seconds or Milliseconds, based on the original setting for this timer.

<p align="center">[[/images/Timers-in-FTC-Blocks/0640-Elapsed-seconds.png|]]<p>

The above Block returns the current elapsed time in Seconds, even if the timer normally provides Milliseconds.

<p align="center">[[/images/Timers-in-FTC-Blocks/0650-Elapsed-milliseconds.png|]]<p>

The above Block returns the current elapsed time in Milliseconds, even if the timer normally provides Seconds.

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

<p align="center">[[/images/Timers-in-FTC-Blocks/0660-Elapsed-resolution.png|]]<p>

The above Block returns a <u>text</u> field indicating whether the timer was created for SECONDS or MILLISECONDS.

<p align="center">[[/images/Timers-in-FTC-Blocks/0670-Elapsed-log.png|]]<p>

The above Block writes a message to the system log file, for later analysis.  The message shows the timer's current elapsed time in its specified units, preceded by "TIMER:" and a custom **text label** for identification in the (very detailed) log file.  Logging can be a useful substitute for Telemetry, when studying a sequence of very close events, disconnected events, or rare events.  Elsewhere this FTC wiki describes downloading system logs for [Robot Controller (RC) phones](Managing-a-Smartphone-Robot-Controller#Downloading-the-Log-File) and for [REV Control Hubs](Managing-a-Control-Hub#Downloading-the-Log-File).

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

<p align="center">[[/images/Timers-in-FTC-Blocks/0680-Elapsed-to-text.png|]]<p>

The above Block returns a <u>text string</u>, converted from the timer's numeric value of elapsed time.  This allows combining the value with other text; here is an example:

<p align="center">[[/images/Timers-in-FTC-Blocks/0690-example-to-text.png|]]<p>

<a name="getRunTime"></a>
### .

Lastly, there is a time-related Block in the LinearOpMode menu (top of list at left side).  This method, called 'getRuntime', returns the time in Seconds since the OpMode was started by pressing the INIT button.

<p align="center">[[/images/Timers-in-FTC-Blocks/0700-get-Runtime.png|]]<p>

Think of Runtime as a special timer instantiated as the first action in the initialize section of your OpMode -- except it can only be read, and <u>cannot be reset</u>.  Runtime starts from zero and is not affected by pressing the START button.  None of the above ElapsedTime methods can operate on Runtime; it's not an instance of that class.  However the getRuntime Block **can be used directly** in Math, Logic, Telemetry and DbgLog operations without needing an ElapsedTime method to retrieve its contents.

&nbsp;<p>

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

## Multiple Timers and Potential Uses

You can create and use **multiple timers**, resetting and reading them at various points in your OpMode.  They can overlap, and have no effect on each other.  It's best to give them meaningful names, like LifterLoopTimer or TimeSinceStart or GrabberSafetyTimer.

This tutorial described basic use of Timers in Blocks programming.  Timers also offer many **advanced capabilities** in FTC robotics, including:

* stall detection
* using gamepad buttons as analog inputs
* complex task automation in Auto and TeleOp
* custom PI and PID control algorithms

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers in FTC Blocks]]</i><p>

***

<br><i>Questions, comments and corrections to: westsiderobotics@verizon.net</i>
<br>
<br>

<!-- 
This text does not appear at the published wiki.

-->