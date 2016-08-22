# Overview

The MobileRQ iOS SDK enables iOS application developers to interact with MobileRQ. It performs the following services:

* Collect data you share and sends it to the MobileRQ service
* Process responses from the MobileRQ service
* Process push messages sent by the MobileRQ service
* Display rich content within the app

We hope this document gets you up and running with the MobileRQ iOS SDK quickly. If you have any questions or comments, feel free to email support@mobilerq.com and we will help you in any way we can.

# XCode Project Setup

You need to add the MRQSDK to your XCode project and link a few libraries. In this guide, we will start with a new Single View Application project called Doughnut.

[[new-single-view-project.png]]

[[new-project-options.png]]

## Add MRQSDK Library to Your Project

Using Finder, drag and drop the contents of MRQSDK-<version>.zip into your Xcode project. Make sure “Copy items if needed", "create groups”, and your target are checked.

[[add-files-options.png]]

## Link Libraries

The MRQSDK library uses Objective-C categories. You add the `-ObjC` linker flag to your project, otherwise you will see "unrecognized selector" error when you call MRQSDK methods. Select your project and then select Build Settings. Search for the setting Other Linker Flags or find it in the Linking section. Add `-ObjC` to the Other Linker Flags in Build Settings.

[[linker-flags.png]]

Next link required libraries. Select the Project Target > Build Phases > Link Binary with Libraries and add the following:

* libMRQSDK-<version>.a
* CoreLocation.framework
* AdSupport.framework (set status to Optional)
* UIKit.framework
* Foundation.framework
* CoreGraphics.framework

[[link-libraries.png]]

# Sample App Implementation

## Connecting Delegate and Client ID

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
    kMRQTags : @[ @"sprinkles" ],
    kMRQProperties : @{@"favouriteColour" : @"liquorice"}, // context property
  };
}

- (void)mrqsdk:(MRQSDK *)mrq updateWithMatches:(NSInteger)matching
{
  NSLog(@"New content matches! %ld", matching);
}

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
  // configure MRQSDK
  [MRQSDK shared].clientID = @"ece97064-b901-46e6-9bb5-c40d60a2e0db";
  [MRQSDK shared].delegate = self;
  // refresh content
  [[MRQSDK shared] refresh];
  return YES;
}
@end
```

This very basic implementation shares a single tag with the MobileRQ service called "sprinkles" and logs the number of matches sent by the MobileRQ service. After configuring MRQSDK, this example calls `[[MRQSDK shared] refresh]` which sends the current app context to the MobileRQ service and downloads matching content. You could run the app now, but it won't display content, yet. You need to add a view.

## MobileRQ Content Views

MobileRQ iOS SDK provides two separate user interface controls for displaying matching content to end-users of your application. Which control you choose depends on the requirements of your application. Many applications will use both. The following table summarizes the differences between the two controls. See the sections that follow for detailed steps getting started with each control.

|                    | MRQContentTableViewController     | MRQSlotViewController              |
| ------------------ | --------------------------------- | ---------------------------------- |
| Number of contents | Any number of matching contents   | Exactly 1 or 0 matching content    | 
| Scaling            | Scaled to fit control width       | Scaled to fill control             |
| Cropping           | Content is never cropped          | Content is cropped to fill control |
| Aspect ratio       | Aspect ratio is maintained        | Aspect ratio is maintained         |
| Scrolling          | Vertical scrollbars as needed     | No scrollbars                      |

### MrqViewControler

`MrqViewControler` is the supertype of both `MRQContentTableViewController` and `MRQSlotViewController`, and it provides properties and functionality needed by both controls.

* Automatic refresh of new content received from MobilerRQ services.

* Optional property `slotName` sets the slot name for content displayed in this control. Only content designated for the this slot name will be displayed in this control. If `slotName` is `null`, only content not assigned a slot will be displayed in this control. For more information on slots, see [MobileRQ Slots User Guide](http://example.com/todo).

* Message `selectContent` filters content before being displayed to the user. By default, this message implements the slot name filtering logic described above. Applications needing fine control over content filtering should overwrite this message.

* Optional property `delegate` which allows injection of custom view and tap event handling behavior. `MRQViewControllerDelegate` is described later in this document.

* Optional property `noContentView` which defines what should be displayed when there is no matching content available.

Please see `MrqViewControler.h` and the accompanying documentation for detailed information about this class.

