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

```gradle
dependencies {
    compile project(':mrq-sdk-android-x.x.x')
    compile 'com.android.support:support-v4:21.+'
    compile 'com.google.android.gms:play-services:6.5.+'
}
```

# Android Permissions

The MrqSdk requires the following permissions:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

# Configure MrqSdk

Typically one instance of MrqSdk would be instantiated in an Android application’s Application class. In addition to being instantiated, MrqSdk must be initialized. The init() method accepts two parameters:

* `application` - typically `this`
* `clientId` - your application’s MobileRQ provided client ID (a UUID).

```java
public class ExampleApplication extends Application {
    private static final String clientId = "00000000-0000-0000-0000-000000000000";

    private MrqSdk mrqSdk = new MrqSdk();
   
    @Override
    public void onCreate(){
        super.onCreate();
        mrqSdk.init(this, clientId);
    }
}
```

# Interfaces to Implement

There are two interfaces you will need to implement. The MrqSdkListener can be implemented to give any Activity a reference to your MrqSdk instance. Its onMrqSdkListenerActivityCreated() method will be called with a reference to MrqSdk whenever the activity is created. At a minimum, you will need to use onMrqSdkListenerActivityCreated() to provide your implementation of MrqDataProvider to MrqSdk. Retain a reference to the MrqSdk instance so that you can call refreshOffers() as appropriate.

The MrqDataProvider interface must be implemented so that MrqSdk can collect data about the user’s context. Typically you would implement it in your MainActivity and call MrqSdk.setDataProvider() in onMrqSdkListenerActivityCreated().

```java
public class MainActivity extends Activity implements MrqSdkListener, MrqDataProvider {

    private MrqSdk mrqSdk;

    @Override  // from MrqSdkListener
    public void onMrqSdkListenerActivityCreated(MrqSdk mrqSdk) {
        this.mrqSdk = mrqSdk;  // save reference to MrqSdk for later use
        mrqSdk.setDataProvider(this);
        mrqSdk.startMonitoringLocation(); // optional
        mrqSdk.refreshOffers(); // optional
    }

    @Override  // from MrqDataProvider
    public MrqUserContext currentUserContext() {
        // Build MrqUserContext
        Map<String,String> properties = new HashMap<String,String>();
        Map<String, Set<String>> tags = new HashMap<String, Set<String>>();
        List<MrqEvent> events = new ArrayList<MrqEvent>();
        return new MrqUserContext(properties, tags, events);
    }
}
```