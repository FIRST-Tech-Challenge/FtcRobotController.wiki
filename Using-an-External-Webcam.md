## Introduction
The FTC Game Manual Part 1 allows USB Video Class (UVC) compatible cameras for robot vision tasks. 

If you are using a Control Hub, then you will need to use an external webcam, since the Control Hub does not include a camera.

If you are using an Android phone as your Robot Controller, then you have the option of using an external webcam instead of the phone's built-in camera.  This allows the camera and RC phone to each be placed in a convenient, safe and effective location on the robot.  However, this also adds cost and weight, and the robot wiring is more complex.  

Video feed and image preview are available on the RC and DS devices with a webcam.

## Type of External Camera

Theoretically, any USB Video Class (UVC) camera should work with the FTC system.  However, FIRST recommends using UVC web cameras from Logitech.  The following cameras have been tested and calibrated to work accurately with FTC software:

*	[Logitech C270 HD Webcam](https://www.logitech.com/en-us/product/hd-webcam-c270)
*	[Logitech C310 HD Webcam](https://www.logitech.com/en-us/product/hd-webcam-c310?crid=34) 
*	[Logitech C920 HD Webcam](https://www.logitech.com/en-us/product/hd-pro-webcam-c920s?crid=34)

Calibrating a UVC camera is an optional, advanced task.  Instructions for creating a calibration file are in the comments of the [_teamwebcamcalibrations.xml_](https://github.com/ftctechnh/ftc_app/blob/master/TeamCode/src/main/res/xml/teamwebcamcalibrations.xml) file in the ftc_app project folder (visit this [link](https://github.com/ftctechnh/ftc_app/blob/master/TeamCode/src/main/res/xml/teamwebcamcalibrations.xml) for an online copy of the file).

## Control Hub
### Connecting the Camera

The UVC camera plugs directly into the USB 2.0 port on the REV Control Hub.  Unlike the REV Expansion Hub, there is no need for an external USB hub.

<p align="center">[[/images/Using-an-External-Webcam/USB-camera-Control-Hub.jpg|Control Hub and webcam.]]<p>

### Camera Configuration

Before using the external camera, it must be added to the active configuration file as a USB-connected device.

Use the Configure Robot menu item on the paired Driver Station phone to add the webcam as a USB-connected device to an existing or newly created configuration file.  Note that the Scan operation for the Configure Robot activity should detect the webcam and give it a default name of "Webcam 1".

<p align="center">[[/images/Using-an-External-Webcam/webcam-config-CH.jpg]]<p>

You can keep this default name (the sample modes reference this name) or change it.  If you change the webcam name, make sure your op modes refer to this new name.

### Sample Op Modes

When the configuration has been saved and activated, the external UVC camera can be programmed for robot vision tasks.

The FTC software offers "webcam" versions of its sample Blocks and Java Op Modes, showing how to use the external UVC camera for Vuforia or TensorFlow operations.  

<p align="center">[[/images/Using-an-External-Webcam/TFODSampleOpMode.jpg]]<p>

Before editing an Op Mode, verify that the intended configuration (with camera) is active.  Also verify that the name referenced in the Op Mode matches the name specified in the configuration file. 

<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/blockswebcam.png" width="500"><br/>


<p align="center"><img src="https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/uvc/images/uvcdiagram.png" width="400"><br/>
