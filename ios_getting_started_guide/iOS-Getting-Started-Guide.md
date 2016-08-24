# Overview

The MobileRQ iOS SDK enables iOS application developers to interact with MobileRQ. It performs the following services:

* Collect data you share and sends it to the MobileRQ service
* Process responses from the MobileRQ service
* Process push messages sent by the MobileRQ service
* Display rich content within your app

This document provides a basic introduction to working with the MobileRQ iOS SDK. For detailed technical documentation, see the header files (`*.h`) and the API documentation included with the SDK distribution.

If you have any questions or comments, feel free to email support@mobilerq.com and we will help you in any way we can.

# Xcode Project Setup

You need to add the MobileRQ iOS SDK to your Xcode project and link a few libraries. In this guide, we will start with a new Single View Application project called Doughnut.

[[new-single-view-project.png]]

[[new-project-options.png]]

## Add MobileRQ iOS SDK Library to Your Project

Download the latest [MobileRQ iOS SDK](https://github.com/mobilerq/mobilerq/tree/master/dist/mrq-sdk-ios). Unpack the file contents to the location of your choice. Using Finder, drag and drop the contents of `MRQSDK-<version>.zip` into your Xcode project. Make sure “Copy items if needed", "create groups”, and your target are checked.

[[add-files-options.png]]

## Link Libraries

The MobileRQ iOS SDK library uses Objective-C categories. You add the `-ObjC` linker flag to your project, otherwise you will see "unrecognized selector" error when you send `MRQSDK` messages. Select your project and then select Build Settings. Search for the setting Other Linker Flags or find it in the Linking section. Add `-ObjC` to the Other Linker Flags in Build Settings.

[[linker-flags.png]]

Next link required libraries. Select the **Project Target > Build Phases > Link Binary with Libraries** and add the following:

* libMRQSDK-<version>.a
* CoreLocation.framework
* AdSupport.framework (set status to Optional)
* UIKit.framework
* Foundation.framework
* CoreGraphics.framework

[[link-libraries.png]]

# Connecting to MobileRQ

Your app must implement the `MRQSDKDelegate` protocol. `MRQSDKDelegate` defines the methods your app will use to share data for targeting and be notified when new content is available. Any object in your app may adopt the `MRQSDKDelegate` protocol. In this example we'll use `AppDelegate`. 

To add `MRQSDKDelegate` to `AppDelegate` you need to import `MRQSDK.h` in `AppDelegate.h` and adopt the `MRQSDKDelegate` protocol.

```objc
#import <UIKit/UIKit.h>
#import "MRQSDK.h"

@interface AppDelegate : UIResponder <UIApplicationDelegate, MRQSDKDelegate>

@property (strong, nonatomic) UIWindow *window;

@end
```

Now that AppDelegate adopts the `MRQSDKDelegate` protocol you need to implement the required methods in `AppDelegate.m`. The example below shows a very basic implementation. Additionally, you need to set the MRQSDK client ID and the delegate when the app starts. Do this in `UIApplication application:didFinishLaunchingWithOptions:`. Get your client ID using the [MobileRQ Administration](https://app.mobilerq.com/admin/settings/apps.html) portal.


```objc
#import "AppDelegate.h"

@implementation AppDelegate

- (NSDictionary *)mrqsdkRequestData:(MRQSDK *)mrq
{
  NSDictionary *flight = @{
    kMRQFlightDepartureTime : @"2016-07-13T13:00:00Z",
    kMRQFlightAirline : @"UA",
    kMRQFlightAirline : @"LAX",
    kMRQFlightDestination : @"PDX",
    @"ReservationNumber" : @"123456" // flight property
  };
  NSArray *flights = @[ flight ];
  NSDictionary *trip = @{kMRQTripFlights : flights};
  NSArray *trips = @[ trip ];
  return @{
    kMRQUserTrips : trips,
    kMRQTags : @[ @"sprinkles" ], // tags
    kMRQProperties : @{@"favouriteColour" : @"liquorice"}, // context property
  };
}

- (void)mrqsdk:(MRQSDK *)mrq updateWithMatches:(NSInteger)matching
{
  NSLog(@"New content matches! %ld", matching);
}

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
  [MRQSDK shared].clientID = @"ece97064-b901-46e6-9bb5-c40d60a2e0db";
  [MRQSDK shared].delegate = self;
  [[MRQSDK shared] refresh];
  return YES;
}
@end
```

This very basic implementation shares a single tag with the MobileRQ service called "sprinkles" and logs the number of matches sent by the MobileRQ service. After configuring `MRQSDK`, this example calls `[[MRQSDK shared] refresh]` which sends the current app context to the MobileRQ service and downloads matching content. 

At this point you can test that your app is linking with the library and communicating with MobileRQ servers. It won't display content, yet. For that you need a view. Run your Doughnut:

[[run1.png]]

In the Xcode output window you should see something like `2016-08-23 11:17:15.732 Doughnut[5516:118078] New content matches! 0`. This tells us that MobileRQ is not matching content. To match content we need to add a campaign using [MobileRQ](https://app.mobilerq.com). The following is a basic checklist for creating a campaign from scratch:

1. [Create new content](https://app.mobilerq.com/admin/creative/new.html), including an image and copy, to be delivered to your app
2. [Create a new audience](https://app.mobilerq.com/admin/audience/new.html) that targets the "sprinkles" tag
3. [Create a new in-app display campaign](https://app.mobilerq.com/admin/campaign/new.html) and add your creative, audience, and app, and be sure to check **Ready to go live**

Run Doughnut again. This time in the Xcode output window you should see something like `2016-08-23 11:17:15.732 Doughnut[5516:118078] New content matches! 1`. You got content!

[[run2.png]]

# MobileRQ Content Views

MobileRQ iOS SDK provides two separate user interface controls for displaying matching content to end-users of your application. Which control you choose depends on the requirements of your application. Many applications will use both. The following table summarizes the differences between the two controls. See the sections that follow for detailed steps getting started with each control.

|                    | MRQContentTableViewController     | MRQSlotViewController              |
| ------------------ | --------------------------------- | ---------------------------------- |
| Number of contents | Any number of matching contents   | Exactly 1 or 0 matching content    | 
| Scaling            | Scaled to fit control width       | Scaled to fill control             |
| Cropping           | Content is never cropped          | Content is cropped to fill control |
| Aspect ratio       | Aspect ratio is maintained        | Aspect ratio is maintained         |
| Scrolling          | Vertical scrollbars as needed     | No scrollbars                      |

## MrqViewController

`MrqViewController` is the supertype of both `MRQContentTableViewController` and `MRQSlotViewController`, and it provides properties and functionality needed by both controls:

* Automatic refresh of new content received from MobileRQ services.

* Optional property `slotName` sets the slot name for content displayed in this control. Only content designated for the this slot name will be displayed in this control. If `slotName` is `null`, only content not assigned a slot will be displayed in this control. For more information on slots, see [MobileRQ Slots User Guide](http://example.com/todo). `slotName` may be set using **Interface Builder** (as a **User Defined Runtime Attribute**), or programmatically.

* Message `selectContent` filters content before being displayed to the user. By default, this message implements the slot name filtering logic described above. Applications needing fine control over content filtering should overwrite this message.

* Optional property `delegate` which allows injection of custom view and tap event handling behavior. `MRQViewControllerDelegate` is described later in this document.

* Optional property `noContentView` which defines what should be displayed when there is no matching content available.

## MRQViewControllerDelegate

`MRQViewControllerDelegate` is used by `MrqViewController` to handle content view and tap events. `MRQViewControllerDefaultDelegate` is a default implementation of `MRQViewControllerDelegate` that handles view and tap events as follows:

* `didViewContent:withView:withSdk:`: An API call is made to MobileRQ to record the transaction
* `didTapContent:withView:withSdk:`: An API call is made to MobileRQ to record the transaction, and the content URL is opened on the device

View and tap analytic data is available in your [Dashboard](https://app.mobilerq.com/admin/dashboard.html).

Many applications will use `MRQViewControllerDefaultDelegate` as-is. For our Doughnut sample app, we will extend `MRQViewControllerDefaultDelegate` to add basic logging. Add `CustomViewControllerDelegate.h` to your project as follows:

```objc
#import "MRQViewController.h"
#import <Foundation/Foundation.h>

@interface CustomViewControllerDelegate : MRQViewControllerDefaultDelegate

@end
```

Add `CustomViewControllerDelegate.m` to your project as follows:

```objc
#import "CustomViewControllerDelegate.h"

/**
 * This class demonstrates a custom MRQViewControllerDelegate implementation for
 * handling content view and tap events. Note that this implementation subclasses
 * MRQViewControllerDefaultDelegate, which provides the default view counting behavior.
 */
@implementation CustomViewControllerDelegate

- (void)didViewContent:(MRQContent *)content withView:(MRQContentView *)view withSdk:(MRQSDK *)sdk
{
  NSLog(@"CustomViewControllerDelegate didViewContent:withView:withSdk:");
  [super didViewContent:content withView:view withSdk:sdk];
}

- (void)didTapContent:(MRQContent *)content withView:(MRQContentView *)view withSdk:(MRQSDK *)sdk
{
  NSLog(@"CustomViewControllerDelegate didTapContent:withView:withSdk:");
  [super didTapContent:content withView:view withSdk:sdk];
}

@end
```

Later, when we instantiate content controls, we will inject our custom delegate by setting `MrqViewController` property `delegate` to an instance of `CustomViewControllerDelegate`.

*Notice to users of MobileRQ iOS SDK versions 1.3 and earlier: `MRQContentTableViewDelegate` has been replaced with `MRQViewControllerDelegate`. You will need to update your application code before you can build with version 1.4. `MRQContentTableViewDelegate` is a more general interface than `MRQContentTableViewDelegate`.*

## MRQContentTableViewController

In order to instantiate and wire-up the `MRQContentTableViewController` complete the following steps:

1. Update `ViewController.h` to include `MRQContentTableViewController.h` and extend `MRQContentTableViewController`:

   ```objc
   #import <UIKit/UIKit.h>
   #import "MRQContentTableViewController.h"
   
   @interface ViewController : MRQContentTableViewController

   @end
   ```

2. Add a `UITableView` as a subview to your view controller. Select the `Main.storyboard` in your app to access **Interface Builder**. In the **Object Library**, select a `UITableView` and drag it into your view. Add constraints to the table view as follows so it fills the entire view:

   [[tableconstraints.png]]

3. Next, connect the controller to the `UITableView`. Press and hold the control key, then click the view controller and drag to the table view. Release both buttons and select the tableView outlet.

   [[tablecontrollertoview.png]]

   Make sure the connections are linked properly by selecting the table view controller. In the utility area you can view connections in the **Connection Inspector**. Verify the controller `tableView` outlet is connected to the table view.
   
4. Finally, connect the custom delegate we created earlier to your view controller. Update `ViewController.m` thusly:

   ```objc
   #import "ViewController.h"
	#import "CustomViewControllerDelegate.h"
	
	@interface ViewController ()
	
	@end
	
	@implementation ViewController
	
	- (void)viewDidLoad {
	  [super viewDidLoad];
	  self.delegate = [CustomViewControllerDelegate alloc];
	}
	
	@end
   ```
	
Now you can run your app in the simulator and see matching content. You should also see log messages indicating your custom delegate is receiving view and tap events.

[[success1.png]]

## MRQSlotViewController

In the previous section we used `MRQContentTableViewController` to display a list of matching content in our Doughnut sample application. Next, we will replace `MRQContentTableViewController` with `MRQSlotViewController`. `MRQSlotViewController` has some important differences:

* `MRQSlotViewController` displays at most one piece of matching content
* `MRQSlotViewController` displays content such that it fills the entire content area of the control (cropping the content if necessary)

Note that `MRQContentTableViewController` and `MRQSlotViewController` are both subtypes of `MrqViewController` which provides common functionality needed by both.

To update our Doughnut sample application, complete the following steps:

1. Update `ViewController.h` to include `MRQSlotViewController.h` and extend `MRQSlotViewController`:

   ```objc
   #import <UIKit/UIKit.h>
   #import "MRQSlotViewController.h"
   
   @interface ViewController : MRQSlotViewController

   @end
   ```

2. The `UITableView` we added for `MRQContentTableViewController` is no longer necessary. Using *Interface Builder*, select the `UITableView`, and press **Delete**.

[[success2.png]]

## Troubleshooting

*Xcode Log Error "unrecognized selector"* - Make sure you added `-ObjC` to your project linker settings. See [Building Objective-C static libraries with categories](https://developer.apple.com/library/mac/qa/qa1490/_index.html).

*Xcode Linker Error "undefined symbols for architecture"* - Make sure each Xcode target that links `libMRQSDK-<version>.a` (including tests) also link all other libraries described in the "Link Libraries" section.

# Monitoring App Location

*Note: Apple has indicated that it may reject applications that use iOS Core Location framework to deliver targeted ads without otherwise enhancing the application's features. If you access the user's location primarily for the purpose of delivering ads using this SDK, the App Store team may reject your application on these grounds.*

 MobileRQ iOS SDK provides two options for monitoring location. You can let the it monitor significant location changes in the background, or your app can monitor location and share updates with MobileRQ iOS SDK. The MobileRQ iOS SDK uses significant location changes to conserve device power, but only receives updates when the device moves 100 meters or more. Your app may have more accurate location updates to share with MobileRQ. [Learn more about getting user location with iOS](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/CoreLocation/CoreLocation.html).

## Starting MRQSDK Location Monitor

 Before you can start location monitoring you must add `NSLocationAlwaysUsageDescription` to the `Info.plist` file. The value of `NSLocationAlwaysUsageDescription` is the message your app will display when it requests authorization to monitor location. [Learn more about `NSLocationAlwaysUsageDescription`](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW18).

It is best to start location monitoring when the application starts. Do this by adding `startMonitoringLocation` to `AppDelegate application:didFinishLaunchingWithOptions:`. This ensures location monitoring is monitoring even when your app is launched from the background. See the following example:

```objc
#import "AppDelegate.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    // set up your app…
    
    // start MRQSDK monitor
    [[MRQSDK shared] startMonitoringLocation];
  
    return YES;
}

@end
```

Calling `startMonitoringLocation` immediately starts monitoring significant location changes. The first time this runs on a device it will prompt the user for authorization to monitor location. You may like to avoid prompting for authorization the very first time the app runs. If so, instead use `startMonitoringLocationIfAuthorized`, which will only start monitoring location if the app has been authorized. This allows you to delay calling `startMonitoringLocation` until later. Since `startMonitoringLocationIfAuthorized` does not collect authorization, you must call `startMonitoringLocation` in your app at least once to enable location monitoring.

## Share Location with MobileRQ iOS SDK

Alternatively, you can manually update the location using `updateLocation` and a `CLLocation` from `CLLocationMonitor`. Use this option if you are already tracking location in the application. To share the location your app already has with MobileRQ:

```objc
[[MRQSDK shared] updateLocation:yourLocation];
```
