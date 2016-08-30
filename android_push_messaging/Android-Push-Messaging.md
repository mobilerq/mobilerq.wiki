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

MobileRQ campaigns may send messages to your app based on geo-location entry and exit. The `MrqPushReceiver` listens for incoming messages and updates MobileRQ views. Add `MrqPushReceiver` to your `AndroidManifest.xml` to ensure the correct content is always displayed in your app.

```xml
<receiver android:name="com.mobilerq.android.sdk.MrqPushReceiver"
          android:permission="com.google.android.c2dm.permission.SEND">
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE"/>
        <category android:name="com.exmaple.yourapp"/>
    </intent-filter>
</receiver>
```


MobileRQ sends the campaign push messages as “message” in the Intent extras bundle. Here is a basic `GcmIntentService` that posts a notification from your app based on a MobileRQ message.

```java
public class GcmIntentService extends IntentService {
    private static final String TAG = GcmIntentService.class.getSimpleName();
    public static final String MESSAGE_KEY = "message";

    public GcmIntentService() {
        super("GcmIntentService");
    }

    @Override
    protected void onHandleIntent(Intent intent) {
        Bundle extras = intent.getExtras();
        GoogleCloudMessaging gcm = GoogleCloudMessaging.getInstance(this);
        String messageType = gcm.getMessageType(intent);
        if (!extras.isEmpty() && GoogleCloudMessaging.MESSAGE_TYPE_MESSAGE.equals(messageType)) {
            Log.i(TAG, "Received: " + extras.toString());
            sendNotification(extras);
        }
        GcmBroadcastReceiver.completeWakefulIntent(intent);
    }

    // Put the MobileRQ message into a notification and post it.
    private void sendNotification(Bundle extras) {
        String msg = extras.getString(MESSAGE_KEY);
        if(msg != null && !msg.isEmpty()) {
            NotificationManager notificationManager =
                    (NotificationManager) this.getSystemService(Context.NOTIFICATION_SERVICE);
            PendingIntent contentIntent = PendingIntent.getActivity(this, 0, new Intent(this, MainActivity.class), 0);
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
