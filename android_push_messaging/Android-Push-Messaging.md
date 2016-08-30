# Overview

[Google Cloud Messaging](https://developers.google.com/cloud-messaging/) allows MobileRQ to push updates to your Android app when new content is available. To enable GCM for Android you must obtain a Google API key, configure MobileRQ to send messages, and configure your app to receive messages.

# Getting Started

The first thing you need to do is make sure you have a Google project set up with a valid API key for GCM. If you do not have a project already set up, you can use Google's setup wizard provided [here](https://developers.google.com/mobile/add).

# MobileRQ Configuration

You must share your Google API key with MobileRQ before MobileRQ can send messages to your app.


1. **Select your app from the [apps list](https://app.mobilerq.com/admin/settings/apps.html) on MobileRQ.**

  [[open-app.png]]

2. **Change the push settings for your App.**

  [[edit-push.png]]

3. **Edit Google Cloud Messaging**

  [[android-push-settings.png]]

4. **Add Google Cloud Messaging API Key to MobileRQ**

  [[android-set-apikey.png]]

5. **Activate Google Cloud Messaging for your App**

  [[activate-android-push.png]]

6. **Verify that MobileRQ is connected to Google Cloud Messaging**

  [[android-push-done.png]]


# Application Changes

There are many ways to add Google Cloud Messaging support to your app. Check out [Set up a GCM Client App on Android](https://developers.google.com/cloud-messaging/android/client) for a basic example implementation.

Your application must share it’s GCM registration ID with MobileRQ before MobileRQ can push messages. Here is an example of a method that you can add to an Activity which will register your app with GCM and send the registration ID to MobileRQ.

```java
private void registerInBackground() {
    new AsyncTask<Void,Void,Boolean>() {
        @Override
        protected Boolean doInBackground(Void... params) {
            try {
                GoogleCloudMessaging gcm =
                        GoogleCloudMessaging.getInstance(getApplicationContext());
                // SENDER_ID is your Google Cloud Console Project Number
                String regid = gcm.register(SENDER_ID);
                mrqSdk.setGcmRegistrationId(regid);
            } catch (IOException ex) {
                Log.e(TAG, "Unable to register with GoogleCloudMessaging", ex);
                return false;
            }
            return true;
        }
    }.execute(null, null, null);
}
```

MobileRQ campaigns may send messages to your app based on geo-location entry and exit. To receive push messages in your application, you should provide an implementation of a [`GcmListenerService`](https://developers.google.com/android/reference/com/google/android/gms/gcm/GcmListenerService).

The data bundle in the [`onMessageReceived(String from, Bundle data)`](https://developers.google.com/android/reference/com/google/android/gms/gcm/GcmListenerService.html#onMessageReceived(java.lang.String, android.os.Bundle)) callback contains information about the push message. The following keys from that bundle correspond to the data set in the fields when [creating a push campaign](https://app.mobilerq.com/admin/campaign/new.html):

| Bundle Key         | Campaign Form Field               |
| ------------------ | --------------------------------- |
| message          | Push Message                      |
| mrqUrl           | Push Message Link                 |

In your implementation, you should call the `MrqSdk.onGcmMessageReceived(Context, Bundle)` static method with the same Bundle provided from [`onMessageReceived(String from, Bundle data)`](https://developers.google.com/android/reference/com/google/android/gms/gcm/GcmListenerService.html#onMessageReceived(java.lang.String, android.os.Bundle)). This method will update your views to display any new content from the push. You can save the data bundle and call `MrqSdk.onGcmMessageReceived(Context, Bundle)` at a later time, but until you do, the push content associated with that message will not be displayed in your app.

The following is an example implementation of a `GcmListenerService` that extracts the "Push Message" and "Push Message Link" (if set on the Campaign edit page), calls `MrqSdk.onGcmMessageReceived`, and creates a notification.

```java
public class MrqGcmListenerService extends GcmListenerService {

    private static final String TAG = MrqGcmListenerService.class.getSimpleName();
    public static final String PUSH_MESSAGE_KEY = "message"; //the "Push Message"
    public static final String PUSH_MESSAGE_LINK_KEY = "mrqUrl"; //the "Push Message Link"

    @Override
    public void onMessageReceived(String from, Bundle data) {
        Log.i(TAG, "Received message in MyGcmListenerService: " + data.toString());
        MrqSdk.onGcmMessageReceived(this, data);
        sendNotification(data);
    }

    private void sendNotification(Bundle extras) {
        String msg = extras.getString(PUSH_MESSAGE_KEY);
        String mrqLink = extras.getString(PUSH_MESSAGE_LINK_KEY);
        Log.i(TAG, "Push Message: " + msg);
        Log.i(TAG, "Push Message Link: " + mrqLink);

        if(msg != null && !msg.isEmpty()) {
            NotificationManager notificationManager =
                    (NotificationManager) this.getSystemService(Context.NOTIFICATION_SERVICE);

            if (mrqLink != null && !mrqLink.isEmpty()) {
                //you could implement deep linking functionality here
            }
            PendingIntent contentIntent = PendingIntent.getActivity(this, 0, new Intent(this, MainActivity.class).setFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP | Intent.FLAG_ACTIVITY_SINGLE_TOP), 0);

            NotificationCompat.Builder mBuilder = new NotificationCompat.Builder(this)
                    .setSmallIcon(R.drawable.ic_launcher)
                    .setContentTitle("Message")
                    .setStyle(new NotificationCompat.BigTextStyle()
                            .bigText(msg))
                    .setContentText(msg);
            mBuilder.setContentIntent(contentIntent);
            notificationManager.notify(1, mBuilder.build());
        }
    }
}
```

Finally, you need to add your `GcmListenerService` implementation to the `AndroidManifest.xml` file:

```xml
<receiver
    android:name="com.google.android.gms.gcm.GcmReceiver"
    android:exported="true"
    android:permission="com.google.android.c2dm.permission.SEND" >
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
        <category android:name="YOUR_PACKAGE_NAME" />
    </intent-filter>
</receiver>
<service
    android:name="com.mobilerq.example.MrqGcmListenerService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
    </intent-filter>
</service>
```
