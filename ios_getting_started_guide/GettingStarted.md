# iOS Getting Started

## Overview

The MobileRQ iOS SDK enables iOS application developers to interact with MobileRQ. It performs the following services:

* Collect data you share and sends it to the MobileRQ service
* Process responses from the MobileRQ service
* Process push messages sent by the MobileRQ service
* Display rich content within the app

We hope this document gets you up and running with the MobileRQ iOS SDK quickly. If you have any questions or comments, feel free to email support@mobilerq.com and we will help you in any way we can.

## Linking to an image

![A test image](fantasyland.png)


## Example code

```objc
#import "AppDelegate.h"

@implementation AppDelegate

- (NSDictionary*) mrqsdkRequestData:(MRQSDK*)mrq {
  NSDictionary *flight = @{
    kMRQFlightDepartureTime : @"2012-07-13T13:00:00Z",
    kMRQFlightAirline : @"UA",
    kMRQFlightAirline : @"LAX",
    kMRQFlightDestination : @"ORD",
    @"ReservationNumber" : @"123456" // flight property
  };
  NSArray *flights = @[ flight ];
  NSDictionary *trip = @{ kMRQTripFlights : flights };
  NSArray *trips = @[ trip ];
  return @{ 
    kMRQUserTrips : trips,
    kMRQTags: @[ @"demo", @"sample app", @"show lots"],
    kMRQProperties: @{ @"favouriteColour": @"liquorice" }, // context property
  };
}

- (void) mrqsdk:(MRQSDK*)mrq updateWithMatches:(NSInteger)matching {
    NSLog(@"New content matches! %ld", matching);
}

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    // configure MRQSDK
    [MRQSDK shared].clientID = @"ece97064-b901-46e6-9bb5-c40d60a2e0db";
    [MRQSDK shared].delegate = self;
    // refresh content
    [[MRQSDK shared] refresh]; 
  
    return YES;
}

@end```