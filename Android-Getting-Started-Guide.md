# Overview

The MobileRQ Android SDK enables Android application developers to interact with MobileRQ. It performs the following services:

* Collect data about the user, their context and the device from the native app
* Send data to MobileRQ offer server
* Process responses from the MobileRQ offer servers
* Display rich HTML5 offers within the app

We hope this document gets you up and running with the MobileRQ Android SDK quickly. If you have any questions, comments, or complaints, feel free to email support@mobilerq.com and we’ll help in any way we can.

# Android Studio Project Setup

You need to add the MrqSdk to your project and configure link in a few libraries. After you download MrqSdk, do the following to set up your project:

1. Open Android Studio
2. Go to File > New Module > Import from .JAR or .AAR Package
3. Select mrq-sdk-android-x.x.x.jar you downloaded
4. Add MrqSdk, Android Support v4 library (21 or newer), and Google Play Services (6.5 or newer) as dependencies to your build.gradle file and sync the project. Your dependencies should look something like this:
```
dependencies {
    compile project(':mrq-sdk-android-x.x.x')
    compile 'com.android.support:support-v4:21.+'
    compile 'com.google.android.gms:play-services:6.5.+'
}
```
