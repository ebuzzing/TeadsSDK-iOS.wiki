Note the TeadsSDK is targeted to run on devices with iOS 6.0 or newer.

##Incorporate the Teads iOS SDK##

TeadsSDK distribution package is a downloadable archive that contains the following resources:
  * `TeadsSDK.framework` 

First, copy `TeadsSDK.framework` file inside your project's directory. 

* Open Xcode and load your target application project to start configuring the integration.

* In the **Project Navigator**,

  * Right-click on the Frameworks group and select **"Add files to... "** and choose **TeadsSDK.framework**.

[[addframework.png]]

Check that `TeadsSDK.framework` appears in the **General** tab of your project, in **Embedded Binaries** and **Link Frameworks and Libraries** lists.

[[general_framework.png]]

Check that `TeadsSDK.framework` appears in the **Build Phases** tab of your project, in **Link Binaries With Libraries** and **Embed Frameworks** lists.

[[build_phases_framework.png]]

###Configure Build Phases###
Now add all the required iOS Frameworks listed below if your application is not already using them:

* `AVFoundation.framework`
* `AdSupport.framework`
* `CFNetwork.framework`
* `CoreMedia.framework`
* `CoreVideo.framework`
* `CoreMotion.framework`
* `CoreLocation.framework`
* `CoreTelephony.framework`
* `EventKit.framework`
* `Foundation.framework`
* `MediaPlayer.framework`
* `MessageUI.framework`
* `Security.framework`
* `Social.framework`
* `SystemConfiguration.framework`
* `Twitter.framework`
* `UIKit.framework`

Also add the following dynamic libraries
* `libz.dylib`
* `libsqlite3.0.dylib`


###Configure Build Settings###
The TeadsSDK requires the -ObjC linker flag to be set. Open the "Build Settings" tab, in the "Linking" section, locate the "Other Linker Flags" setting and add the "-ObjC" flag:

[[obj-c.png]]

##Using the Teads iOS SDK in your app##

After all setup steps are completed, the TeadsSDK is ready to be used within an iOS application.
Since the TeadsSDK is a Framework, the header import should look like this:

  ```objective-c 
#import <TeadsSDK/TeadsSDK.h>
  ```

Go to your any view controller and add these to lines to check everything has been set up correctly : 

  ```objective-c 
// Set the debug level to verbose 
[TeadsLog setLevelType:TeadsDebugLevelVerbose];

// Set the debug level to verbose 
TeadsLogInfo(@"Framework has been set up correctly");
  ```     
Launch your app and check the output logs. If you see ```Teads_Info: Framework has been set up correctly```, you should now be ready to implement one of our [[Ad Format Types|Ad-Format-Types]].

Next step : [[Ad Format Types|Ad-Format-Types]]