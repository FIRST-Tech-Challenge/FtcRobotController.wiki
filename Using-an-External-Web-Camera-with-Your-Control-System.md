## Introduction
The FTC Game Manual Part 1 allows USB Video Class (UVC) compatible cameras for robot vision tasks.  Teams may use an external camera instead of the Robot Controller (RC) phone’s built-in camera.

If you are using a Control Hub and would like to incorporate computer vision into your op mode, then you will need to use an external webcam, since the Control Hub does not include a camera.

If you are using an Android phone as your Robot Controller, then you have the option of using an external webcam instead of the phone's built-in camera.  This allows the camera and RC phone to each be placed in a convenient, safe and effective location on the robot.  However, this also adds cost and weight, and the robot wiring is more complex.  

Video feed and image preview are available on the RC and DS devices

## Type of External Camera

Theoretically, any USB Video Class (UVC) compliant camera should work with the FTC system.  The following cameras have been tested and calibrated to work accurately with FTC software:

*	[Logitech C270 HD Webcam](https://www.logitech.com/en-us/product/hd-webcam-c270)
*	[Logitech C310 HD Webcam](https://www.logitech.com/en-us/product/hd-webcam-c310?crid=34) 
*	[Logitech C920 HD Webcam](https://www.logitech.com/en-us/product/hd-pro-webcam-c920s?crid=34)

As a general rule, Logitech UVC webcams seem to work well with the FTC software.  

Calibrating a UVC camera is an optional, advanced task.  Instructions for creating a calibration file are in the comments of the [_teamwebcamcalibrations.xml_](https://github.com/ftctechnh/ftc_app/blob/master/TeamCode/src/main/res/xml/teamwebcamcalibrations.xml) file in the ftc_app project folder (visit this [link](https://github.com/ftctechnh/ftc_app/blob/master/TeamCode/src/main/res/xml/teamwebcamcalibrations.xml) for an online copy of the file).

<br/>

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/uvcdiagram.png" width="400"><br/>
