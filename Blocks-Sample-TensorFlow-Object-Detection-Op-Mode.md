### Creating the Op Mode
You can use the sample "ConceptTensorFlowObjectDetection" as a template to create your own Blocks op mode that uses the TensorFlow technology to "look for" any game elements, and determine the relative location of any identified elements.  

* If you are using a REV Control Hub with an externally connected webcam as your Robot Controller, select "ConceptTensorFlowObjectDetection" as the sample op mode from the dropdown list on the Create New Op Mode dialog box.
* If you are using an Android smartphone as your Robot Controller, select "ConceptTensorFlowObjectDetection" as the sample op mode from the dropdown list on the Create New Op Mode dialog box.

Press "OK" to create the new op mode.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/blocksConceptTensorFlowWebcam.png]]<br/>Create an Op Mode with ConceptTensorFlowObjectDetection as its template.<p> 

Your new op mode should appear in the editing pane of the Blocks Development Tool screen.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/blocksMyExample.png]]<br/>Your newly created op mode will have the ConceptTensorFlowObjectDetection blocks included.<p> 

### Initializing the System
Let's take a look at the initial blocks in the op mode.  The first block in the op mode (excluding the comment blocks) initializes the Vuforia library on the Android Robot Controller.  This is needed because the TensorFlow Lite library will receive image data from the Vuforia library. Also, in the screenshot below, the Vuforia system will use an externally connected webcam named "Webcam 1" (which should match the camera name in your robot's configuration file).

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/blocksInit.png]]<br/>Initialize the Vuforia and TensorFlow libraries.<p>

In the screenshot shown above, the sample op mode disables the camera monitoring window on the Robot Controller.  If you are using a REV Robotics Control Hub as your Robot Controller (which lacks a touch screen) you normally want to disable the camera monitoring window and use the Camera Stream function instead to view the output of the webcam.  If you are using an Android phone as your Robot Controller, however, you can enable the camera monitoring window so you can see the camera output on the Robot Controller's touch screen.

You can initialize both the Vuforia and the TensorFlow libraries in the same op mode.  This is useful, for example, if you would like to use the TensorFlow library to determine the ring stack and then use the Vuforia library to help  the robot autonomously navigate on the game field to navigate to the appropriate target zone from its starting position.

Note that in this example the ObjectTracker parameter is set to true for this block, so an _object tracker_ will be used, in addition to the TensorFlow interpreter, to keep track of the locations of detected objects.   The object tracker _interpolates_ object recognitions so that results are smoother than they would be if the system were to solely rely on the TensorFlow interpreter.

Also note that the Minimum Confidence level is set to 70%.  This means that the TensorFlow library needs to have a confidence level of 70% or higher in order to consider an object as being detected in its field of view.  You can adjust this parameter to a higher value if you would like the system to be more selective in identifying an object.

If a camera monitor window is enabled for the TensorFlow library, then the confidence level for a detected target will be displayed near the bounding box of the identified object (when the object tracker is enabled).  For example, a value of "0.92" indicates a 92% confidence that the object has been identified correctly.

When an object is identified by the TensorFlow library, the op mode can read the "Left", "Right", "Top" and "Bottom" values associated with the detected object.  These values correspond to the location of the left, right, top and bottom boundaries of the detection box for that object.  These values are in pixel coordinates of the image from the camera.

The origin of the coordinate system is in the upper left-hand corner of the image.  The horizontal (x) coordinate value increases as you move from the left to the right of the image.  The vertical (y) coordinate value increases as you move from the top to the bottom of the image.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/landscapeCoordinate.png]]<br/>The origin of the image coordinate system is located in upper left hand corner.<p>

In the landscape image above, the approximate coordinate values for the Left, Top, Right, and Bottom boundaries are 455, 191, 808, and 547 respectively (pixel coordinates).  The width and height for the landscape image above is 1280 and 720 respectively.

### Activating TensorFlow
In this example, the Op Mode activates the TensorFlow object detector before waiting for the start command from the Driver Station.  This is done so that the user can access the "Camera Stream" preview from the Driver Station menu while it waits for the start command. Also note that in this example, the op mode does not activate the Vuforia tracking feature, it only activates TensorFlow object detection.  If you want to incorporate Vuforia image detection and tracking you will also need to activate (and later deactivate when you are done) the Vuforia tracking feature.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/blocksTensorFlowActivate.png]]<br/>Activate TensorFlow.<p>

### Setting the Zoom Factor
When TensorFlow receives an image from the robot's camera, the library downgrades the resolution of the image (presumably to achieve a higher detection rate).  As a result, if a target is at a distance of around 24" (61cm) or more, the detection accuracy of the system tends to diminish.  This degradation can occur, even if you have a very accurate inference model.  

You can specify a zoom factor in your op mode to offset the effect of this automatic scaling by the TensorFlow library.  If you specify a zoom factor, the image will be cropped by this factor and this artificially magnified image will be passed to the TensorFlow library. The net result is that the robot is able to detect and track an object at a significantly larger distance.  The webcams and built-in Android cameras that are typically used by FTC teans have high enough resolution to allow TensorFlow to "see" an artificially magnified target clearly.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/setZoom.png]]<br/>Set Zoom Factor.<p>

If a zoom factor has been set, then the Camera Stream preview on the Driver Station will show the cropped area that makes up the artificially magnified image.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/magnifiedArea.png]]<br/>Camera stream preview indicating magnified area (at a distance of about 4 feet or 1.2 meters).<p>

### Iterating and Processing List of Recognized Objects
The op mode will then iterate until a Stop command is received.  At the beginning of each iteration, the op mode will check with the object detector to see how many objects it recognizes in its field of view.  In the screenshot below, the variable "recognitions" is set to a list of objects that were recognized using the TensorFlow technology.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/whileLoop.png]]<br/>The op mode gets a list of recognized objects with each iteration of the while loop.<p>

If the list is empty (i.e., if no objects were detected) the op mode sends a telemetry message to the Driver Station indicating that no items were detected.

If the list is not empty, then the op mode iterates through the list and calls a function "displayInfo" to display information via telemetry about each detected object.

### Modifying the Sample Op Mode to display Target Zone
Let's modify the sample Blocks Op Mode so it will indicate which target zone the robot should drive to.  Using the Blocks editor, modify the conditional clause for an empty list (i.e., no targets detected) so that a telemetry message indicating that zone A should be targeted by the robot (see screenshot below).

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/targetZoneA.png]]<br/>If the list is empty indicate target zone A.<p>

Also, use the Blocks editor to modify the function "displayInfo" to check the labels of the recognized object.  If the label reads "Single" then send a telemetry message to indicate target zone B.  If the label reads "Quad" then send a telemetry message to indicate target zone C.  If the label is neither "Single" or "Quad" send a telemetry message indicating that the target zone is unknown.

Note that in this example, since the op mode iterates through the list of recognized objects, the target zone that is displayed on the driver station will be determined by the label of the last recognized object in the list.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/otherTargetZones.png]]<br/>Check the recognized object's label to see which target zone to go after.<p> 

Save the op mode and re-run it.  The op mode should display the target zone based on the label of the last recognized object in its list of recognized objects.  Note that if you test this op mode with multiple ring stacks, the order of the detected objects can change with each iteration of your op mode.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/modifiedBlocksExample.png]]<br/>The modified op mode should indicate target zone based on the label of last recognized object in its list.<p>

### Important Note Regarding Image Orientation
If you are using a webcam with your Robot Controller, then the camera orientation is fixed in landscape mode.  However, if you are using a smartphone camera, the system will interpret images based on the phone's orientation (Portrait or Landscape) at the time that the TensorFlow object detector is created and initialized.  

Note that for the Ultimate Goal presented by QualComm Challenge, the default TensorFlow inference model is optimized for a camera in landscape mode. 
 This means that it is better to orient your camera in landscape mode if you use this default inference model because you will get more reliable detections.

In our example, if you execute the TensorFlowObjectDetection.initialize block while the phone is in Portrait mode, then the images will be processed in Portrait mode.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/tfodPortrait.png]]<br/>If you initialize the detector in Portrait mode, then the images are processed in Portrait mode.<p>

The "Left" and "Right" values of an object's bounding box correspond to horizontal coordinate values, while the "Top" and "Bottom" values of an object's bounding box correspond to vertical coordinate values.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/tfodBoundaries.png]]<br/>The "Left" and "Top" boundaries of a detection box when the image is in Portrait mode.<p>

If you want to use your smartphone in Landscape mode, then make sure that your phone is in Landscape mode when the TensorFlow object detector is initialized.  Landscape mode is preferable for this season's game since it offers a wider field of view so that all three minerals can fit in a single image.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/tfodLandscape.png]]<br/>The system can also be run in Landscape mode.<p>

If the phone is in Landscape mode when the object detector is initialized, then the images will be interpreted in Landscape mode.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/tfodBoundariesLandscape.png]]<br/>The "Left" and "Top" boundaries of a detection box when the image is in Landscape mode.<p>

Note that Android devices can be locked into Portrait Mode so that the screen image will not rotate even if the phone is held in a Landscape orientation.  If your phone is locked in Portrait Mode, then the TensorFlow object detector will interpret all images as Portrait images.  If you would like to use the phone in Landscape mode, then you need to make sure your phone is set to "Auto-rotate" mode.  In Auto-rotate mode, if the phone is held in a Landscape orientation, then the screen will auto rotate to display the contents in Landscape form.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/autorotate.png]]<br/>Auto-rotate must be enabled in order to operate in Landscape mode.<p>

### Deactivating TensorFlow
When the example Op Mode is no longer active (i.e., when the user has pressed the stop button on the Driver Station) the Op Mode will attempt to deactivate the TensorFlow library before it's done.  It's important to deactivate the library to free up system resources.

<p align="center">[[/images/Blocks-Sample-TensorFlow-Object-Detection-Op-Mode/blocksTensorFlowDeactivate.png]]<br/>Deactivate TensorFlow.<p>

### Using a Custom Inference Model

Users with advanced programming knowledge can use Google's [TensorFlow Object Detection API](https://github.com/tensorflow/models/tree/master/research/object_detection) to create their own custom inference model.  If you have a custom inference model, you can import that model into a Blocks op mode, and use it to look for and track custom targets.

