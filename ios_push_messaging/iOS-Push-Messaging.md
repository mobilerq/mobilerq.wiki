# Overview

To enable push notifications in your app you must create a certificate and key configured for push using the Apple Developer Portal, download the certificate and key to your machine, and then upload your certificate and key to the MobileRQ service.

## Creating a Certificate and Key for Push

1. Log into the [Apple Developer Portal](https://www.google.com/url?q=https://developer.apple.com/account/ios&sa=D&ust=1472514261282000&usg=AFQjCNFhuP9evO83j_wggrjh2k3U7TdmnA) select **Identifiers**. Find your App ID or create a new one.

   [[identifiers.png]]

2. You must use an explicit App ID for push notifications. You can not use `*` in the Bundle ID. When creating an App ID select **Explicit App ID**.

   [[explicit.png]]

3. Select your App ID and verify Push Notifications are enabled. **Development** must be enabled during development and **Distribution** must be enabled before you can submit to the App Store. If Push Notifications are not enabled then **Edit** the App ID.

   [[editbutton.png]]

4. Edit the App ID to enabled push notifications. For development choose **Development SSL Certificate**. For the app store choose the **Production SSL Certificate**. Follow Apple's instructions.

   [[createcertbutton.png]]

5. Download and open the certificate. This launches the **Keychain Access** application.

   [[download.png]]

6. In **Keychain Access**, select your certificate. Control+click the certificate and choose **Export**.

   [[export.png]]

7. Save your certificate file in **Personal Information Exchange (.p12) Format**. Remember your password. You'll use it in a second.

   [[fileformat.png]]

8. Update and download the provisioning profile for your app. Open the profile with Xcode. [Learn more about provisioning profiles](https://www.google.com/url?q=https://developer.apple.com/library/mac/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Chapters/ProvisioningDevelopment.html&sa=D&ust=1472514261300000&usg=AFQjCNHgEIDVqFHSMN6DUFIHZ9LDO8f5QA).

   [[provisioningprofile.png]]

## Upload the Certificate and Key to MobileRQ Service

1. Select your App on [MobileRQ](https://app.mobilerq.com/admin/login).

   [[selectyourapp.png]]

2. Change the Push Settings for the App.

   [[changepushsettings.png]]

3. Configure the App Push Provider Add iOS to the App.

   [[pushprovider.png]]

4. Choose the `.p12` containing your **Certificate and Key**. Use the password you entered when you exported the `.p12` from **Keychain Access**. Select **Development Certificate** if the App ID is provisioned for development. Save your changes.

   [[choosep12.png]]

5. Activate Push for your App.

  [[activate.png]]

6. Success!

  [[success.png]]

## Register for Remote Notifications

Before you add MobileRQ push notifications, your app needs to register for remote push notifications. If you app already receive push notifications, this step is not required. Make the following changes to your `UIApplicationDelegate` which will register the app for push notifications when it launches.

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Set up your app…

   // Register your app for remote push notifications
    [application registerUserNotificationSettings:[UIUserNotificationSettings settingsForTypes:(UIUserNotificationTypeSound | UIUserNotificationTypeAlert | UIUserNotificationTypeBadge) categories:nil]];
    // Optionally log remote notifications
   NSLog(@"Launched with notification: %@", launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]);

   return YES;
}
- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings {
    // Register to receive notifications
    [application registerForRemoteNotifications];
}

- (void)application:(UIApplication*)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData*)deviceToken
{
    // Optionally log device token errors
   NSLog(@"Registered for Remote Notifications");
}
-(void) application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
    // Optionally log remote notifications
   NSLog(@"Received notification: %@",userInfo);
}
- (void)application:(UIApplication*)application didFailToRegisterForRemoteNotificationsWithError:(NSError*)error
{
   // Optionally log registration errors
   NSLog(@"Failed to get token, error: %@", error);
}
```

This very basic implementation registers for remote notifications, logs the device token, and logs remote notifications. Once you have downloaded the provisioning profile for your app from Apple, you can run this on Xcode. Remote push doesn't work in the simulator, so you need to test with a tethered iOS device. When you run the app, if everything is configured correctly, iOS will call `application:didRegisterForRemoteNotificationsWithDeviceToken:` and the Xcode log will contain the message "Registered for Remote Notifications." Now you are ready to connect your app to the MobileRQ service.

## Register for MobileRQ Notifications

The next example adds MRQSDK and displays messages in an `UIAlertView`. After receiving a message from the MobileRQ service you should refresh the MRQSDK and then display the content view.

```objc
- (void) showPushMessageWithData:(NSDictionary *)data {
    id message = data[@"aps"][@"alert"];
    if(message) {
        UIAlertView *alertView = [[UIAlertView alloc] initWithTitle:@"Message" message:message delegate:nil cancelButtonTitle:@"Ok" otherButtonTitles:nil];
        [alertView show];
    }
}
- (void) showMRQPushMessageWithData:(NSDictionary *)data {
    id message = data[@"aps"][@"alert"];
    if(message) {
        UIAlertView *alertView = [[UIAlertView alloc] initWithTitle:@"Message" message:message delegate:self cancelButtonTitle:@"Cancel" otherButtonTitles:@"Show", nil];
        [alertView show];
    }
}
- (void)alertView:(UIAlertView *)alertView clickedButtonAtIndex:(NSInteger)buttonIndex {
    if (buttonIndex > 0) {
        // Show button was tapped
        [[MRQSDK shared] refresh];
        // Present MRQ content view...
    }
}
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Set up your app and register for push notifications…

   // Handle push notifications that launched the app
   if([[MRQSDK shared] application:application didFinishLaunchingWithOptions:launchOptions]) {
        [self showMRQPushMessageWithData: launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]];
    } else {
        [self showPushMessageWithData: launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]];
    }

   return YES;
}
- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings {
    // Register to receive notifications
    [application registerForRemoteNotifications];
}

- (void)application:(UIApplication*)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData*)deviceToken {
    // Share the deviceToken with MRQSDK
    [[MRQSDK shared] registerDeviceToken:deviceToken];
}
-(void) application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo {
    // Handle notifications while the app is running
    if([[MRQSDK shared] application:application didReceiveRemoteNotification:userInfo]) {
        [self showMRQPushMessageWithData:userInfo];
    } else {
        [self showPushMessageWithData:userInfo];
    }
}
```

MRQSDK will log your device token in the Xcode log. Use the device token to send test messages using the MobileRQ service.

To send a test push, open the settings for your [App on the MobileRQ Service](https://app.mobilerq.com/admin/settings/apps.html). Choose **Test Push Settings**.

[[tosend.png]]

Send a message directly to your device by typing in the device token printed by Xcode and a push message. Press **send**. After a few moments your app should log the message in Xcode.

[[tosend2.png]]

# More Questions?

We're happy to help. Send questions to support@mobilerq.com.