Installing the modified Traccar Client application on an Android device is simple.

Firstly, ensure the device allows installation of applications from unknown sources.

From the Android Studio website:

>Android protects users from inadvertent download and install of apps from locations other than a first-party app store, such as Google Play, which is trusted. Android blocks such installs until the user opts into allowing the installation of apps from other sources. The opt-in process depends on the version of Android running on the user's device:

>On devices running **Android 8.0 (API level 26)** and higher, users must grant permission to install apps from a source that isn't a first-party app store. To do so, they must enable the _‘Allow app installs’_ setting for that source within the _‘Install unknown apps’_ system settings screen.

<p align="center">
<img src="https://developer.android.com/images/publishing/publishing_unknown_apps_sm.png">
</p>

>On devices running **Android 7.1.1 (API level 25)** and lower, users must enable the _‘Unknown sources’_ setting in _‘Settings > Security’_
<p align="center">

<img src="https://developer.android.com/images/publishing/publishing_unknown_sources_sm.png">
</p>

>Note: Some network providers do not allow users to install apps from unknown sources.

Once this step is complete, simply download the [apk](https://github.com/Danielle-Heinrich/ICT-Project/blob/master/traccar-client-release.apk) file onto the chosen device and open it to install the application.

Once installed, you can configure the application to work with the server.

The ‘Device identifier’ should have a value unique to the server – by default the value is the IMEI number of the device, which ensures distinctiveness. In the ‘About’ tab, there is a button that allows you to set the ‘Device identifier’ value to the IMEI number.

The ‘Server address’ should be the IP address of the server you intend to forward GPS location data to. It should be in the following format: ‘127.0.0.1’.

The ‘Server port’ should be the port number of the server that you intend to forward GPS location data to. By default, the value is ‘5030’. The 5030 port accepts and decodes incoming ‘TLT-2H’ message protocols, which is the protocol that the application by default is transmitting. It is not necessary to change this number, unless you change the protocol that the Android application is transmitting or you change the port configuration on the server.

‘Frequency’ is the duration in seconds that you wish to report location data to the server.

‘Location provider’ allows you to specify how location data is obtained by the device.

Once the device is configured, press the ‘Service status’ switch to commence transmitting location data to the chosen server. You can view transmission logs under the ‘Status’ tab.