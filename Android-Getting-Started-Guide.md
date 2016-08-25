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
3. Select mrq-sdk-android-x.x.x.aar you downloaded
4. Add MrqSdk, Android Support v4 library (21 or newer), and Google Play Services (6.5 or newer) as dependencies to your build.gradle file and sync the project. Your dependencies should look something like this:

```gradle
dependencies {
    compile project(':mrq-sdk-android-x.x.x')
    compile 'com.android.support:support-v4:21.+'
    compile 'com.google.android.gms:play-services:7.5.0'
}
```

# Android Permissions

The MrqSdk requires the following permissions:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

# Configure MrqSdk

Typically one instance of MrqSdk would be instantiated in an Android application’s `Application` class. In addition to being instantiated, MrqSdk must be initialized. The `init()` method accepts two parameters:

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

There are two interfaces you will need to implement. The `MrqSdkListener` can be implemented to give any [Activity](https://developer.android.com/reference/android/app/Activity.html) a reference to your MrqSdk instance. Its `onMrqSdkListenerActivityCreated()` method will be called with a reference to MrqSdk whenever the activity is created. At a minimum, you will need to use `onMrqSdkListenerActivityCreated()` to provide your implementation of `MrqDataProvider` to MrqSdk. Retain a reference to the MrqSdk instance so that you can call `refresh()` as appropriate.

The `MrqDataProvider` interface must be implemented so that MrqSdk can collect data about the user’s context. Typically you would implement it in your MainActivity and call `MrqSdk.setDataProvider()` in `onMrqSdkListenerActivityCreated()`.

```java
public class MainActivity extends Activity implements MrqSdkListener, MrqDataProvider {

    private MrqSdk mrqSdk;

    @Override  // from MrqSdkListener
    public void onMrqSdkListenerActivityCreated(MrqSdk mrqSdk) {
        this.mrqSdk = mrqSdk;  // save reference to MrqSdk for later use
        mrqSdk.setDataProvider(this);
        mrqSdk.startMonitoringLocation(); // optional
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

Once you have your `MrqSdk` all wired up, getting new content is easy! Simply call `refresh()`:

```java
mrqSdk.refresh();
```

# Tracking Customer

Track your customers across devices by sharing a customer ID with the MrdSdk. You can use any value for your customer ID, but choosing the correct customer ID is critical to making MobileRQ easy to use. Your customer ID must have the following properties:

* **Uniquely identify the customer** - A customer’s given name would not be a very good ID, but the customer’s email address would acceptable since each customer has a unique address.
* **It must be stable (rarely change)** - To simplify your data you’ll need an ID that changes rarely. For this reason, basing the ID on the customer’s home or work address would require a data migration each time the address is changed.
* **It must be available in your mobile app and your backend systems** - Both your app and backend databases must agree on the customer’s ID before MobileRQ can match content to customers. It’s best to use the same ID in all your applications.

The Customer ID can be based on PII, like an email address or a government ID, but it’s your responsibility to securely share this with MobileRQ. Consider using bcrypt to create a hash of the PII. Examples of IDs you could hash and send to MobileRQ as a Customer ID are:

* Personal email address
* Social login ID
* Loyalty membership ID
* Government ID
* Personal telephone number

You can set the Customer ID using the following:

```java
mrqSdk.setCustomerId("your-customer-id");
```

# Displaying Content

The MobileRQ SDK provides two out of the box tools to help you get content showing up in your app.

- **`MrqContentListFragment`** (or `MrqContentListSupportFragment`): A [Fragment](https://developer.android.com/guide/components/fragments.html) that is used to display multiple pieces of MobileRQ served content.

- **`MrqSlotView`**: A [View](https://developer.android.com/reference/android/view/View.html) that is used to display a single piece of MobileRQ served content.

Determining which tool to use depends on the requirements of your application. Many applications will use both. The following table summarizes the main differences between the two controls.

|                    | MrqContentListFragment            | MrqSlotView                        |
| ------------------ | --------------------------------- | ---------------------------------- |
| Number of contents | Any number of matching contents   | Exactly 1 or 0 matching content    |
| Scaling            | Scaled to fit control width       | Scaled to fill control             |
| Cropping           | Content is never cropped          | Content is cropped to fill control |
| Aspect ratio       | Aspect ratio is maintained        | Aspect ratio is maintained         |
| Scrolling          | Vertical scrollbars as needed     | No scrollbars                      |


Both `MrqContentListFragment` and `MrqSlotView` can be implemented in your application by either adding it to a xml layout file, or by defining it programmatically. The following sections will provide examples describing how to add these tools to your application. The `slot_name` and `limit` parameters in these examples are optional. By default, a `slot_name` is not assigned, and no `limit` is set.

### Adding a `MrqContentListFragment` to your Application

To add a `MrqContentListFragment` to a xml layout file, simply use the `<fragment>` tag, with the `name` field set appropriately:

```xml
<fragment android:name="com.mobilerq.android.sdk.MrqContentListFragment"
    xmlns:mrq="http://schemas.android.com/apk/res-auto"
    android:id="@+id/promotions_list"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    mrq:limit="15"
    mrq:slot_name="Promotions Screen"/>
```

To create a `MrqContentListFragment` programmatically, you should use the static `newInstance` constructor provided:

```java
MrqContentListFragment.newInstance("Promotions Screen", 15);
```

### Adding a `MrqSlotView` to your Application

`MrqSlotView` is a `View`, so you can use the name directly in the xml layout file:

```xml
<com.mobilerq.android.sdk.MrqSlotView
    xmlns:mrq="http://schemas.android.com/apk/res-auto"
    android:id="@+id/shopping_cart_promotion_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    mrq:slot_name="Shopping Cart"/>
  ```

Here is an example of creating a `MrqSlotView` programmatically in an `Activity`'s `onCreate()` method:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    MrqSlotView view = new MrqSlotView(this);
    view.setSlotName("Shopping Cart");
    view.setLoadAnimationEnabled(true);
    setContentView(view);
}
```

# Reacting When New Content is Available

In order to be alerted when MobileRQ served content is changed, you can register a listener. The SDK provides a
`OnContentUpdateListener` interface, which contains a `onContentUpdate` callback method that you implement. This
method is called whenever the device receives new MobileRQ content. To register a listener, you should use the
static method `registerContentUpdateListener()`.

Here is a simple example demonstrating how to register to receive content change callbacks in an `Activity`

```java
public class MainActivity extends Activity implements MrqSdk.OnContentUpdateListener {

    //...

    @Override
    protected void onStart() {
        super.onStart();
        MrqSdk.registerContentUpdateListener(this, this); //register the listener
    }

    @Override
    protected void onStop() {
        super.onStop();
        MrqSdk.unregisterContentUpdateListener(this, this); //unregister the listener
    }

    @Override
    public void onContentUpdate(List<MrqContent> content) {
        //content was updated
        Log.i("MainActivity", "Found " + content.size() + " content!");
    }
}
```

# Content Click Handling

By default, when a user taps MobileRQ served content that contains a `URL` (set in the [Content Edit Page](https://app.mobilerq.com/admin/creative/new.html)), the MobileRQ SDK will attempt to open the `URL` in the device's default web browser. Tapping MobileRQ served content without a `URL` will perform no action. Occasionally, you will want to override this behavior to provide custom functionality, such as deep linking. To do this, you need to provide an implementation for the `void onContentClick()` callback method. `onContentClick()` will provide the `MrqContentView` that was clicked, which you can use to determine behavior. How you implement this callback is slightly different for `MrqContentListFragment` and `MrqSlotView`.

### Custom Click Behavior for `MrqContentListFragment`

To override content click behavior in a `MrqContentListFragment`, you need to override its `void onContentClick(ListView l, MrqContentView v)` method. Here is a simple example of how you might create a `MrqContentListFragment` with custom click handling:

```java
public class DeepLinkingFragment extends MrqContentListFragment {

    //...

    @Override
    public void onContentClick(ListView l, MrqContentView v) {
        Log.i("DeepLinkingFragment", "Overriding Click");
        String destination = v.getContent().getCreativeUrl();
        if (destination != null) {
            Log.i("DeepLinkingFragment", "Redirecting to " + destination);
            //navigate to somewhere in your app!
        }
    }
```

Note: if you override the `onItemClickListener` (without calling `super`) instead of `onContentClick`, MobileRQ will not track the click.

### Custom Click Behavior for `MrqSlotView`

To override content click behavior in a `MrqSlotView`, you need to provide a `MrqSlotView.OnContentClickListener` by using a setter. Here is a simple example of how you might create a `MrqSlotView` with custom click handling:

```java
MrqSlotView deepLinkingView = new MrqSlotView(this);
deepLinkingView.setOnContentClickListener(new MrqSlotView.OnContentClickListener() {
    @Override
    public void onContentClick(MrqContentView v) {
        Log.i("MrqSlotView", "Overriding Click");
        String destination = v.getContent().getCreativeUrl();
        if (destination != null) {
            Log.i("MrqSlotView", "Redirecting to " + destination);
            //navigate to somewhere in your app!
        }
    }
});
```

Note: if you set the `onClickListener` instead of `onContentClickListener`, MobileRQ will not track the click.

# Location Monitoring

The MrqSdk provides two methods of tracking location. You can let the MrqSdk manage the location monitoring by using `startMonitoringLocation()` and `stopMonitoringLocation()`. Start by adding permissions for location services to your manifest and `MrqLocationService` to application portion of the manifest. The `MrqLocationService` uses the Google Fused location provider.

# Location Monitoring

The MrqSdk provides two methods of tracking location. You can let the MrqSdk manage the location monitoring by using `startMonitoringLocation()` and `stopMonitoringLocation()`. Start by adding permissions for location services to your manifest and `MrqLocationService` to application portion of the manifest. The `MrqLocationService` uses the Google Fused location provider.

```xml
<!-- Use ACCESS_FINE_LOCATION if GPS is necessary -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<application...

    <service android:name="com.mobilerq.android.sdk.MrqLocationService" android:label="Location Update Service"/>

</application>
```

Start monitoring location by calling `startMonitoringLocation()`. This uses a 5 minute interval, 1 minute `fastestInterval`, a 45 meter `smallestDisplacement`, and `PRIORITY_BALANCED_POWER_ACCURACY` priority. Call `startMonitoringLocation(locationRequest)` and pass your own `LocationRequest` object if you would like different settings.

```java
// start location monitor
mrqSdk.startMonitoringLocation();

// stop location monitor
mrqSdk.stopMonitoringLocation();
```

Alternatively, you can manually update the location using `updateLocation(Location location)`. Use this option if you’re already tracking location in the application.

# More Questions?

We're happy to help. Send questions to support@mobilerq.com.
