# IFDA
In iOS 13 - you may directly access the advertising identifier without obtaining the users permission. The id that is obtained may or may not existing depending on the users system preferences. There are no options to prompt the user to re-enable access to the advertising identifier.

In iOS 14:
- you still obtain the advertising identifier the same way, but this id will be obfuscated if you have not prompted the user for permission.
- if the users system preference is set to not allow apps to ask to track - using the app tracking transparency framework to prompt for access does nothing (the completion block is called with a status of denied)
- you can only successfully initiate the prompt for permission once - you should check the status first before initiating the promp
```
let status = ATTrackingManager.trackingAuthorizationStatus
```
- initiating the prompt for access will complete with the new status. depending on the status the advertising identifier will be obfuscated or not
```
ATTrackingManager.requestTrackingAuthorization { status in
   ...
}
```

## [User Privacy and Data Use](https://developer.apple.com/app-store/user-privacy-and-data-use/)
Starting with iOS 14.5, iPadOS 14.5, and tvOS 14.5, you’ll need to receive the user’s permission through the AppTrackingTransparency framework to track them or access their device’s advertising identifier. Tracking refers to the act of linking user or device data collected from your app with user or device data collected from other companies’ apps, websites, or offline properties for targeted advertising or advertising measurement purposes. Tracking also refers to sharing user or device data with data brokers.

## [App Tracking Transparency](https://developer.apple.com/documentation/apptrackingtransparency)
You must use the AppTrackingTransparency framework if your app collects data about end users and shares it with other companies for purposes of tracking across apps and web sites. The AppTrackingTransparency framework presents an app-tracking authorization request to the user and provides the tracking authorization status.

## [Request Tracking Authorization](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/3547037-requesttrackingauthorization)
The request for user authorization to access app-related data.

## [Advertising Identifier](https://developer.apple.com/documentation/adsupport/asidentifiermanager/1614151-advertisingidentifier)
The UUID that is specific to a device.