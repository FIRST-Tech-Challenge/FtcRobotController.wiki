### Introduction
The Blocks Development Tool includes a sample op mode that demonstrates how a user can load a custom inference model.  In this example, we will load a TensorFlow inference model from a prior FIRST Tech Challenge season.

### Downloading the .tflite Model
The Robot Controller allows you to load an inference model that is in the form of a TensorFlow Lite (.tflite) file.  If you are a very advanced user, you can use [Google's TensorFlow Object Detection API](https://github.com/tensorflow/models/tree/master/research/object_detection) to create your own custom inference model.  In this example, however, we will use a .tflite file from a prior season (Skystone).

The inference model is available on GitHub at the following link:

[Skystone Tflite File](https://github.com/FIRST-Tech-Challenge/SkyStone/blob/master/FtcRobotController/src/main/assets/Skystone.tflite)

Press the "Download" button to download the file from GitHub to your local device.

<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/downloadTflite.png]]<br/>Press the Download button to download the .tflite file.<p>

### Uploading the .tflite Model to the Robot Controller
Once you have the file downloaded to your laptop, you need to upload it to the Robot Controller.  Connect your laptop to your Robot Controller's wireless network and navigate to the "Manage" page of the system:

<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/manage.png]]<br/>Connect to the Robot Controller's wireless network and navigate to the Manage page.<p>

Scroll towards the bottom of the screen, and click on the "Select TensorflowLite Model File" button to open a dialog box that you can use to select your .tflite file.

<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/selectFile.png]]<br/>Press the "Select TensorflowLite Model File" button.<p>

Use the dialog box to browse for and to select the .tflite file.

<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/dialogBox.png]]<br/>Use the dialog box to find and select your .tflite file.<p>

Press the "Upload" button to upload the file to the Robot Controller.  The words "Tensorflow Lite model upload complete" will appear if the upload was successful.

<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/upload.png]]<br/>Press the "Upload" button to upload the file to the Robot Controller.<p>

### Creating the Op Mode
Click on the "Blocks" tab at the top of the screen to navigate to the Blocks Programming page.  Click on the Create New Op Mode Button to display the Create New Op Mode dialog box.  Specify a name for your new op mode.  Select "ConceptTensorFlowObjectDetectionCustomModel" as the sample op mode that will be used as a template for your new op mode.  Note that if you do not have a webcam configured for your Robot Controller, the dialog box might display a warning message.  You can ignore this warning message.  Press "OK" to create your new op mode.

<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/createNewOpMode.png]]<br/>Use "ConceptTensorFlowObjectDetectionCustomModel" as the template for your new op mode.<p>

The new op mode should appear in edit mode in your browser.  By default, the sample op mode assumes that you are using the smartphone camera with your robot controller. If you are using a webcam, disable the phone-specific initialization block and enable the webcam-specific block.

<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/initialize.png]]<br/>Use the appropriate initialization block for the type of camera used on your robot.<p>

### Loading the Custom Model
Look in the op mode for the programming block "TensorFlowObjectDetectionCustomModel.setModelFromFile" and change the "tfliteModelFilename" from its default value of "WiffleBalls.tflite" to the name of the .tflite file that you uploaded to your robot controller.
 
<p align="center">[[/images/Using-a-Custom-TensorFlow-Model-with-Blocks/skystoneTflite.png]]<br/>Change the tflitemodelFilename to match the name of your uploaded file.<p>




