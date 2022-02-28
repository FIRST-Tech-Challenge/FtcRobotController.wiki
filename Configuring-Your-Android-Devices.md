### What Needs to Be Configured for My Control System?
#### Control Hub Users 

Teams who are using a Control Hub with the integrated Robot Controller will only need to configure a single smartphone for use as a Driver Station.  The process is as follows:
* Rename the smartphone to "\<TEAM NUMBER\>-DS" (where \<TEAM NUMBER\> is replaced by your team number).
* Install the Driver Station (DS) app onto the Driver Station phone.  (The DS app is pre-installed on the REV Driver Hub.)
* Put your phone into Airplane Mode (with the WiFi radio still on).
* Pair (i.e., wirelessly connect) the Driver Station to the Control Hub.

<p align="center">[[/images/Configuring-Your-Android-Devices/ControlHubAndPhone.jpg]]<p>

References to the Driver Station smartphone may instead apply to the [REV Driver Hub](https://docs.revrobotics.com/rev-control-system/driver-hub-gs), which is preloaded with the FTC Driver Station (DS) app.

**IMPORTANT NOTE:** Eventually the Control Hub will need be renamed so that its name complies with Game Manual rule 
\<RS01\>, but for now we will use the Control Hub with its default name.  You can learn how to manage a Control Hub (and modify its name, password, etc.) in [this tutorial](Managing-a-Control-Hub).  

#### Users with Two Android Smartphones
Teams who have two smartphones and are not using a Control Hub will need to configure one smartphone for use as a Robot Controller and a second smartphone for use as a Driver Station.  The process is as follows,
* Rename one smartphone to "\<TEAM NUMBER\>-RC" (replace \<TEAM NUMBER\> with your team number).
* Install the Robot Controller app onto the Robot Controller phone.
* Rename a second smartphone to "\<TEAM NUMBER\>-DS" (where \<TEAM NUMBER\> is replaced by your team number).
* Install the Driver Station app onto the Driver Station phone.  (The DS app is pre-installed on the REV Driver Hub.)
* Put your phones into Airplane Mode (with the WiFi radios still on).
* Pair (i.e., wirelessly connect) the Driver Station to the Robot Controller.

<p align="center">[[/images/Configuring-Your-Android-Devices/twoAndroidPhones.jpg]]</p>

### Renaming Your Smartphones
The official rules of the FIRST Tech Challenge (see \<RS01\>) require that you change the Wi-Fi name of your smartphones to include your team number and “-RC” if the phone is a Robot Controller or “-DS” if it is a Driver Station.  A team can insert an additional dash and a letter (“A”, “B”, “C”, etc.) if the team has more than one set of Android phones.

If, for example, a team has a team number of 9999 and the team has multiple sets of phones, the team might decide to name one phone “9999-C-RC” for the Robot Controller and the other phone “9999-C-DS” for the Driver Station.  The “-C” indicates that these devices belong to the third set of phones for this team.

The name of a Robot Controller phone can be changed in the RC app, using instructions [here](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Managing-a-Smartphone-Robot-Controller#changing-the-name).  It can also be changed at the _Manage_ page from the RC app, a paired DS app, or a connected laptop; click `Apply Wi-Fi Settings` when done.

The name of a Driver Station phone can be changed in the DS app, using instructions [here](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Managing-a-Smartphone-Driver-Station#changing-the-name).

As an alternate, the device names can be changed at the Android system level, as described below.

NOTE: it will take an estimated 5 minutes per phone to complete this task.

| Step| Image |
| ----------- | :---: |
| 1. Browse the list of available apps on the smartphone and locate <br/>the **Settings** icon. Click on **Settings** icon to display the Settings screen. | [[/images/Configuring-Your-Android-Devices/RenameStep1.jpg]] |
| 2. Click on **Wi-Fi** to launch the Wi-Fi screen. | [[/images/Configuring-Your-Android-Devices/RenameStep2.jpg]] |
| 3. Touch the three vertical dots to display a pop-up menu. | [[/images/Configuring-Your-Android-Devices/RenameStep3.jpg]] |
| 4. Select **Advanced** from the pop-up menu. | [[/images/Configuring-Your-Android-Devices/RenameStep4.jpg]] |
| 5. Select **Wi-Fi Direct** from the **Advanced Wi-Fi** screen. | [[/images/Configuring-Your-Android-Devices/RenameStep5.jpg]] |
| 6. Touch the three vertical dots to display a pop-up menu. | [[/images/Configuring-Your-Android-Devices/RenameStep6.jpg]] |
| 7. Select **Configure Device** from the pop-up menu. | [[/images/Configuring-Your-Android-Devices/RenameStep7.jpg]] |
| 8. Use touch pad to enter new name of device. <br/>If the device will be a Robot Controller, specify<br/>your team number and "-RC".  If the device will be<br/>a Driver Station, specify your team number and "-DS".<br/><br/>You can also set the Wi-Fi Direct inactivity<br/>timeout to "Never disconnect" and then hit the<br/>**SAVE** button to save your changes.<br/><br/>Note that in the screenshot shown to the right,<br/>the team number is “9999”.  The “-C” indicates<br/>that this is from the third pair of smartphones for<br/>this team.  The “-RC” indicates that this phone<br/>will be a Robot Controller. | [[/images/Configuring-Your-Android-Devices/RenameStep8.jpg]] |
| 9. After renaming phone, power cycle the device. | 

### Installing the FTC Apps
**As of 2021, the FTC apps (v 6.1 and higher) are no longer available on Google Play.** 

The [REV Hardware Client](https://docs.revrobotics.com/rev-control-system/managing-the-control-system/rev-hardware-client) software will allow you to download the apps to FTC devices: REV Control Hub, REV Expansion Hub, REV Driver Hub, and other FTC-approved Android devices (_see section below, called Updating FTC Apps on Android Phones_). Here are some of the benefits:
* Connect to a REV Control Hub via WiFi.
* One Click update of all software on connected devices.
* Pre-download software updates without a connected device.
* Back up and restore user data from Control Hub.
* Install and switch between DS and RC applications on Android Devices.
* Access the Robot Control Console on the Control Hub.

The FTC app releases are also available on the [FTCRobotController Github repository](https://github.com/FIRST-Tech-Challenge/FtcRobotController/releases). It is possible to "side-load" the FTC apps onto the Robot Controller (RC) and Driver Station (DS) phones. However, this section of the Wiki does **not** include such instructions; other Wiki pages describe side-loading the [RC app]( https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Managing-a-Smartphone-Robot-Controller#updating-the-robot-controller-app) and the [DS app](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Managing-a-Smartphone-Driver-Station#updating-the-driver-station-app).

#### Updating FTC Apps and Firmware on REV Devices (REV Expansion Hub, REV Control Hub, REV Driver Hub)
The [REV Hardware Client](https://docs.revrobotics.com/rev-control-system/managing-the-control-system/rev-hardware-client) software is used to install and update FTC apps, firmware and/or operating systems on FTC devices from REV Robotics. Simply connect the device via USB to your PC with the REV Hardware Client installed and running, and the software will detect connected hardware. After detection, the REV Hardware Client can then [update the FTC Robot Controller (RC) app on a REV Control Hub](https://docs.revrobotics.com/rev-control-system/managing-the-control-system/updating-robot-controller-application), [update the FTC Driver Station (DS) app on a REV Driver Hub](https://docs.revrobotics.com/rev-control-system/managing-the-control-system/updating-the-driver-hub), or [update firmware](https://docs.revrobotics.com/rev-control-system/managing-the-control-system/updating-firmware).

#### Updating FTC Apps on Android Phones
The [REV Hardware Client](https://docs.revrobotics.com/rev-control-system/managing-the-control-system/rev-hardware-client) software is used to install, uninstall, and update apps on Android phones [similar to updating the REV Driver Hub Driver Station App](https://docs.revrobotics.com/rev-control-system/managing-the-control-system/updating-the-driver-hub). However, the phones must have _**Developer Options**_ enabled in order for the phone to be properly recognized and updated by the REV Hardware Client software. The process for enabling Developer Options is as follows:

| Step| Image |
| ----------- | :---: |
| 1. Go to "Settings", then tap "About device" or "About phone". | [[/images/Configuring-Your-Android-Devices/1-developer-options.jpg]] |
| 2. Scroll down, then tap "Build number" seven times.<br/>Depending on your device and operating system, you <br/>may need to tap "Software information", then tap <br/>"Build number" seven times. | [[/images/Configuring-Your-Android-Devices/2a-developer-options.jpg]] [[/images/Configuring-Your-Android-Devices/2b-developer-options.jpg]]|
| 3. Enter your pattern, PIN or password to enable the<br/> Developer options menu. | |
| 4. The "Developer options" menu will now appear in your<br/> Settings menu. Depending on your device, it may appear<br/> under Settings > General > Developer options. | [[/images/Configuring-Your-Android-Devices/4-developer-options.jpg]] |
| 5. To disable the Developer options at any time, tap the switch. | [[/images/Configuring-Your-Android-Devices/5-developer-options.gif]] |

### Placing Phones into Airplane Mode with Wi-Fi On
For the FIRST Tech Challenge competitions, it is important that you place your Robot Controller and Driver Station phones into Airplane mode but keep their Wi-Fi radios turned on.  This is important because you do not want any of the cellular telephone functions to be enabled during a match.  The cellular telephone functions could disrupt the function of the robot during a match.

NOTE: it will take an estimated 2.5 minutes per phone to complete this task.  Also note that the screens displayed on your Android devices might differ slightly from the images contained in this wiki.

| Step| Image |
| ----------- | :---: |
| 1. On the main Android screen of each smartphone, use <br/>your finger to slide from the top of the screen down <br/>towards the bottom of the screen to display the quick <br/>configuration screen.<br/><br/>Note that for some smartphones you might have to swipe <br/>down more than once to display the quick configuration <br/>screen, particularly if there are messages or notifications <br/>displayed at the top of your screen.<br/><br/>Look for the Airplane mode icon (which is shaped like an <br/>airplane) and if the icon is not activated, touch the icon <br/>to put the phone into airplane mode. | [[/images/Configuring-Your-Android-Devices/AirplaneStep1.jpg]] |
| 2. Placing the phone into airplane mode will turn off <br/>the Wi-Fi radio.  If the Wi-Fi icon has a diagonal line <br/>through it (see Step 1 above), then the Wi-Fi radio is <br/>disabled.  You will need to touch the **Wi-Fi** icon on the <br/>quick configuration screen to turn the Wi-Fi radio back <br/>on. | [[/images/Configuring-Your-Android-Devices/AirplaneStep2.jpg]] |

### Pairing the Driver Station to the Robot Controller
#### Control Hub Users
The REV Robotics Control Hub should come with the Robot Controller app pre-installed.  Once you have successfully installed the FTC Driver Station on an Android phone, you will want to establish a secure wireless connection between the Control Hub and the Driver Station.  This connection will allow your Driver Station phone to select op modes on your Robot Controller and send gamepad input to these programs.  Likewise, it will allow your op modes running on your Robot Controller to send telemetry data to your Driver Station phone where it can be displayed for your drivers. The process to connect the two devices is known as “pairing.”

NOTE: the Control Hub does not have its own internal battery.  Before you can connect a Driver Station to the Control Hub, you must connect the Control Hub to a 12V battery.

Also note that it will take an estimated 10 minutes to complete this task.

| Step| Image |
| ----------- | :---: |
| 1. Connect an approved 12V battery to the power <br/>switch (REV-31-1387) and make sure the switch <br/>is in the off position.  Connect the switch to an XT30 <br/>port on the Control Hub and turn the switch on. <br/><br/>The LED should initially be blue on the Control Hub. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep1.jpg]] |
| 2. It takes approximately 18 seconds for the <br/>Control Hub to power on. The Control Hub is <br/>ready to pair with the Driver Station when <br/>the LED turns green. <br/><br/>Note: the light blinks blue every ~5 seconds <br/>to indicate that the Control Hub is healthy. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep2.jpg]] |
| 3. On the Driver Station device, browse the <br/>available apps and locate the **FTC Driver Station** <br/>icon. Tap on the icon to launch the Driver Station <br/>app. <br/><br/>Note that the first time you launch the app <br/>your Android device might prompt you for <br/>permissions that the app will need to run properly.  <br/>Whenever prompted, press **Allow** to grant <br/>the requested permission. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep3.jpg]] |
| 4. Touch the three vertical dots on the upper right <br/>hand corner of the main screen of the FTC Driver <br/>Station app.  This will launch a pop-up menu. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep4.jpg]] |
| 5. Select **Settings** from the pop-up menu. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep5.jpg]] |
| 6. From the **Settings** screen, look for and select <br/>**Pairing Method** to launch the **Pairing** <br/>**Method** screen. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep6.jpg]] |
| 7. Touch the words **Control Hub** to indicate <br/> that this Driver Station will be pairing with <br/> a Control Hub. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep7.jpg]] |
| 8. From the **Settings** screen, look for and select <br/>**Pair with Robot Controller** to launch the **Pair** <br/>**with Robot Controller** screen. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep8.jpg]] |
| 9. From **Pair with Robot Controller** screen, <br/>look for and press the **Wifi Settings** button to <br/>launch the device's Android Wifi Settings screen. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep9.jpg]] |
| 10. Find the name of your Control Hub's wireless <br/>network from the list of available WiFi networks.  <br/>Click on the network name to select the network. <br/><br/>If this is the first time you are connecting <br/>to the Control Hub, then the default network <br/>name should begin with the prefix "FTC-" <br/>("FTC-1Ybr" in this example). <br/><br/>The default network name should be listed on a sticker <br/>attached to the bottom side of the Control Hub. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep10.jpg]] |
| 11. When prompted, specify the password <br/>for the Control Hub's WiFi network and press <br/>**Connect** to connect to the Hub.  Note that the <br/>default password for the Control Hub network <br/>is "password". <br/><br/>Also note that when you connect to the <br/>Control Hub's WiFi network successfully, the <br/>Driver Station will not have access to <br/>the Internet. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep11.jpg]] |
| 12. After you successfully connected to <br/>the Hub, use the back arrow to navigate to <br/>the previous screen.  You should see the <br/>name of the WiFi network listed under "Current <br/>Robot Controller:".  Use the back-arrow <br/>key to return to the Settings screen. <br/>Then press the back-arrow key one more time <br/>to return to the main Driver Station screen.  | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep12.jpg]] |
| 13. Verify that the Driver Station screen has <br/>changed and that it now indicates that it is connected <br/>to the Control Hub.<br/><br/>The name of the Control Hub's WiFi network <br/>(“FTC-1Ybr” in this example) should be displayed in the <br/>Network field on the Driver Station. | [[/images/Configuring-Your-Android-Devices/PairingControlHubStep13.jpg]] |

#### Users with Two Android Smartphones
Important Note: If your Driver Station was previously paired to a Control Hub, and you currently would like to connect to an Android smartphone Robot Controller, then before attempting to pair to the Robot Controller, you should forget the Wi-Fi network for the previous Control Hub (using the Android Wifi Settings screen on the Driver Station) and then power cycle the Driver Station phone.  If the previous Control Hub is powered on and if you haven't forgotten this network, then the Driver Station might try and connect to the Control Hub and might be unable to connect to the Robot Controller smartphone.

Once you have successfully installed the FTC apps onto your Android phones, you will want to establish a secure wireless connection between the two devices.  This connection will allow your Driver Station phone to select op modes on your Robot Controller phone and send gamepad input to these programs.  Likewise, it will allow your op modes running on your Robot Controller phone to send telemetry data to your Driver Station phone where it can be displayed for your drivers. The process to connect the two phones is known as “pairing.”

Note that it will take an estimated 10 minutes to complete this task.

| Step| Image |
| ----------- | :---: |
| 1. On the Robot Controller device, browse the <br/>available apps and locate the **FTC Robot Controller** <br/>icon. Tap on the icon to launch the Robot Controller <br/>app. <br/><br/>Note that the first time you launch the app <br/>your Android device might prompt you for <br/>permissions that the app will need to run properly.  <br/>Whenever prompted, press **Allow** to grant <br/>the requested permission. | [[/images/Configuring-Your-Android-Devices/PairingNewStep1.jpg]][[/images/Configuring-Your-Android-Devices/PairingNewStep1b.jpg]]|
| 2. Verify that the Robot Controller app is running.  <br/>The **Robot Status** field should read “running” if it <br/>is working properly. | [[/images/Configuring-Your-Android-Devices/PairingNewStep2.jpg]] |
| 3. On the Driver Station device, browse the <br/>available apps and locate the **FTC Driver Station** <br/>icon. Tap on the icon to launch the Driver Station <br/>app. <br/><br/>Note that the first time you launch the app <br/>your Android device might prompt you for <br/>permissions that the app will need to run properly.  <br/>Whenever prompted, press **Allow** to grant <br/>the requested permission. | [[/images/Configuring-Your-Android-Devices/PairingNewStep3.jpg]]<br/>[[/images/Configuring-Your-Android-Devices/PairingNewStep3b.jpg]] |
| 4. Touch the three vertical dots on the upper right <br/>hand corner of the main screen of the FTC Driver Station <br/>app.  This will launch a pop-up menu. | [[/images/Configuring-Your-Android-Devices/PairingNewStep4.jpg]] |
| 5. Select **Settings** from the pop-up menu. | [[/images/Configuring-Your-Android-Devices/PairingNewStep5.jpg]] |
| 6. From the **Settings** screen, look for and select <br/>**Pairing Method** to launch the **Pairing** <br/>**Method** screen. | [[/images/Configuring-Your-Android-Devices/PairingNewStep6.jpg]] |
| 7. Verify that the **Wifi Direct** mode is selected, which means <br/> that this Driver Station will be pairing with <br/> another Android device. <br/><br/> | [[/images/Configuring-Your-Android-Devices/PairingNewStep7.jpg]] |
| 8. From the **Settings** screen, look for and select <br/>**Pair with Robot Controller** to launch the **Pair**<br/>**with Robot Controller** screen. | [[/images/Configuring-Your-Android-Devices/PairingNewStep8.jpg]] |
| 9. Find the name of your Robot Controller from the <br/>list and select it.<br/><br/>After you have made your selection, use the back-arrow key to return to the Settings <br/>screen.<br/><br/>Then press the back-arrow key one more time to return to the main Driver Station screen. | [[/images/Configuring-Your-Android-Devices/PairingNewStep9.jpg]] |
| 10. When the Driver Station returns to its main <br/>screen, the first time you attempt to connect to the <br/>Robot Controller a prompt should appear on the Robot Controller screen.<br/><br/>Click on the **ACCEPT** button to accept the connection <br/>request from the Driver Station. | [[/images/Configuring-Your-Android-Devices/PairingNewStep10.jpg]] |
| 11. Verify that the Driver Station screen has <br/>changed and that it now indicates that it is connected to the Robot Controller.<br/><br/>The name of the Robot Controller’s remote network <br/>(“9999-C-RC” in this example) should be displayed in the <br/>Network field on the Driver Station. | [[/images/Configuring-Your-Android-Devices/PairingNewStep11.jpg]] |
| 12. Verify that the Robot Controller screen has <br/>changed and that it now indicates that it is connected to the Driver Station.<br/><br/>The Network status should read “active, connected” on the Robot Controller’s main screen. | [[/images/Configuring-Your-Android-Devices/PairingNewStep12.jpg]] |
