### Team Details:

### Name: Duy Hoang Ho Class ID: 16

### Partner Name: Rishita Chowdary Bobba Class ID: 4
### Note: In order for this to work properly, please try to deploy it to a real Android Device and test it out! My emulators in Android Studio keeps showing Google Plex (which I did not set to) as its current location.
# Objective:
To build a basic Android application that integrates the Google Maps API to show the current location of the device along with a marker (whenever is clicked) that shows the Current Location along with positional information such as Latitude and Longitude.  
# Approach:
The application contains two main features that are separated into two main activities:
- Camera: The camera feature is directed mainly to show how to get access to the camera via user's permission. If permission is granted, the app will open the built-in camera and let the user take some picture
- Location: Location is demonstrated within the given source code as well. However, the current location for the tutorial source code is hardcoded to a certain measure of latitude and longitude which is Sydney. Therefore, in order to modify this to work more dynamically, we need to enable the GPS location from the phone in order to gain access to the current/recent device location. Whether the app can display the device location or not depends entirely upon the user's consent. No developer can gain access to the device's hardware without the user's authorization. Thus, we assume that location is always displayed under user's permission in this context
# Screenshots:

_This is the declaration of all necessary global variables for this app. Here we also set the default location for the Maps to display. This will be replaced as soon as the most recent location is updated. However, this may be shown as an output because once the program executes, there will be 2 options: current location (if user grants permission to GPS location), or null which is therefore substituted by the program's default location (Sydney)_
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture.PNG

_Once the map loads, this is the main function that calls other core member functions such as getDevicePermission, updateLocationUI, and getDeviceLocation._
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture0.PNG

_This function will initially check if the permission has been previously granted so that it can determine how precise the returned location should be. It not, it will open a request form to make a popup dialog box to the user asking whether the user lets the app access the current location of the app. 
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture1.PNG)

_Per response of the user, the app will direct the response (associated with a request code) to the callback function of the getLocationPermission method. If the location is granted, it will set the mLocationPermissionGranted = true and Else If the location is not granted in return, it will leave it as false. Afterwards, it will call the updateLocationUI to update the corresponding change_
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture2.PNG)

_UpdateLocationUI method: this function is responsible for whether the My Location button will be displayed on the map based on the user's permission. If permission is granted, the circle icon on the top right corner will show. Otherwise, it will be disabled._
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture3.PNG)
_getDeviceLocation is the last function to be called by the onMapReady function that is responsible for retrieving the current user location after permission has been granted/rejected. If permission is granted, it will go ahead and apply the FusedLocationProviderClient to retrieve the most accurate and recent location of the device. If this is the very first time this device is activated or if the permission is rejected, the default location will be applied in either case._
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture5.PNG)

_This is the most important part before the program even launches. In order for the API to function, the API_Key is needed. it can be activated through console.developer.google.com. Please also remember to enable services and APIs for this to be valid_ 
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture6.PNG)

_Demo of the Maps Application_

![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture7.PNG)

_When the current location marker is clicked, it will show the current latitude and longitude of the current location_

![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture8.PNG)

_There is one strange glitch (I supposed) in the Android Studio Emulator as I always see GooglePlex as my location regardless of my position whether I'm in 64110 or 64112._

![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Capture9.PNG)

# Code Explanation:
This ICP revolves around the concept of using API and enforcing real-time location for the device. API is really important nowadays because it provides accurate information and real-time accessibility, therefore databases are always on-the-go, updated, and maintained properly. The use of made-up data and other forms of data population will only serve as demo and presentation only before it can be taken as seriously as a professional and functional app.

In order for the Google Maps APIs for Android to function well, developers will need three things:

_ API KEYS: this was explained in the screenshot section that it can be created for free on the Google Developer site with enabling the Google Maps API to be given an API key to inject to the gradle.properties file in the gradle bundle of the program.
_GOOGLE PLAY SERVICES: users will need to install the sdks related to Google Play Services in the SDKs section of the Android Studio in order for the Google Services to work.
_ USER_PERMISSION: in order for the API to have access to the hardware of the device, user will need to act as the catalyst to fire up the process. With the user permission grant, the Map Activity can be executed successfully.

A large portion of the code was provided from the Google Link in the reference section of the ICP 5 assignment. 

However, in order for these snippets of course, a lot of gradle syncing and debugging occurred to me during the process while trying to launch the tutorial app and also while trying to incorporate new changes from the reference to the existing project. There was an error from the reference that crashed the project many times before I figured it out as well. The error was that in the getDeviceLocation() method, the task that was returned from the FusedLocationProviderClient was successful, but it returned a null instance which will crash the program once the getLatitude() and getLongitude() are called due to a call/access to a null instance. This led to program crash on launch. 

Afterwards, my solution was to add an if statement to catch whether the variable mLastKnownLocation that was assigned by the FusedLocationProviderCLient is ever null. If it is, use the default location instead.

# Video Demo:
[![Video Demo](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/Preview.PNG)](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-5/ICP%205.mp4)
# References:

Google Android Tutorial and Resources

Tutorial Source Code

Google GitHub repo Demo Source Code
