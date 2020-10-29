### Introduction
Teams have the option of using a custom TensorFlow object detection model to detect objects other than the current season's game elements.  This tutorial demonstrates how use a pretrained model to look for and track everyday objects.  This particular tutorial uses the OnBot Java programming tool, but teams can also use Android Studio or the Blocks programming tool to implement this example.

This tutorial assumes that you have already completed the steps in [a previous TensorFlow tutorial](Using-a-Custom-TensorFlow-Model-with-Java).  If you have not yet completed the steps in the [previous TensorFlow tutorial](Using-a-Custom-TensorFlow-Model-with-Java), then please do so before continuing with this tutorial.

### Obtaining the Pretrained Model and Label Map
The custom inference model must be in the form of a TensorFlow Lite (.tflite) file.  For this example, we will use the same Mobilenet object detection model that is used in Google's [example TensorFlow Object Detection Android app](https://github.com/tensorflow/examples/tree/master/lite/examples/object_detection/android).
