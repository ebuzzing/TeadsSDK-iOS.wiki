###Display an inRead in a Web View

Import the ```TeadsNativeVideo.h``` header file in your view controller's header file:

  ```objective-c
#import <TeadsSDK/TeadsNativeVideo.h>
  ```

Declare that your view controller implements the TeadsNativeVideoDelegate protocol :
  ```objective-c
@interface MyViewController : UIViewController <UIWebViewDelegate, TeadsNativeVideoDelegate>
  ```
Declare a ```TeadsNativeVideo *teadsInRead``` property :
  ```objective-c
@property (nonatomic, strong) TeadsNativeVideo *teadsInRead;
  ```

Add the following code to your view controller's viewDidLoad method :

```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  // Create the teadsInRead with a PLACEMENT_ID, a PlaceHolder Text, an UIWebView, a rootViewController and a delegate
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID" placeholderText:@"YOUR_PLACEHOLDER" webView:self.webView rootViewController:self delegate:self]; 
  ...
}
  ```

**Explanations for “YOUR_PLACEHOLDER”**

_“YOUR_PLACEHOLDER”_ must be a NSString containing a CSS-based syntax, used to target the HTML node that will be used to place the inRead ad. 

_You must specify a <u>unique</u> HTML node in the web page._

* Target a HTML node with parameter ```id="myElementID"```:
    ```objective-c
@"#myElementID"
```

* Target the first `<p></p>` node in the node with ```class="myClass"```:
    ```objective-c
@".myClass > p"
```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

Add the following code to your view controller's viewWillAppear and viewWillDisappear methods

```objective-c
-(void)viewWillAppear:(BOOL)animated {
  [super viewWillAppear:animated];

  // ... your other -viewWillAppear code ..

  // Call the load method to load the content of the ad inside the container
  [self.teadsInRead load];
}

-(void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    
   // ... your other -viewWillDisappear code ..

    [self.teadsInRead cleanWithViewController:self];
}
  ```


For further informations about inRead and TeadsNativeVideo integration, you can [[go to Good Practises|Good-Practises]].


### Receiving InRead Delegate Callbacks

TeadsNativeVideoDelegate includes a variety of optional callbacks that you may choose to implement in your view controller. Using these delegate methods, you can be notified of events such as when an ad has successfully loaded, or when the ad is about to present or dismiss a modal view.

  ```objective-c
#pragma mark - TeadsNativeVideoDelegate

 @optional


/**
 * NativeVideo Failed to Load
 *
 * @param interstitial  : the TeadsNativeVideo object
 * @param error         : the TeadsError object
 */
- (void)teadsNativeVideo:(TeadsNativeVideo *)nativeVideo didFailLoading:(TeadsError *)error;

/**
 * NativeVideo Will Load (loading)
 *
 * @param interstitial  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillLoad:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Load (loaded successfully)
 *
 * @param interstitial  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidLoad:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Start Playing (loading)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillStart:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Start Playing (playing)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidStart:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Stop Playing (stopping)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillStop:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Stop Playing (stopped)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidStop:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Pause (paused)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidPause:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Resume (playing)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidResume:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Mute Sound
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidMute:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Unmute Sound
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidUnmute:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Was Clicked
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWasClicked:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Stop Playing (stopped)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidClickBrowserClose:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Take Over Fullscreen (expanding)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillTakeOverFullScreen:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Take Over Fullscreen (expanded)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidTakeOverFullScreen:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Will Dismiss (closing)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoWillDismiss:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Did Dismiss (closed)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoDidDismiss:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Skip Button Was Tapped (skip button pressed)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoSkipButtonTapped:(TeadsNativeVideo *)nativeVideo;

/**
 * NativeVideo Skip Button Did Show (skip button appeared)
 *
 * @param nativeVideo  : the TeadsNativeVideo object
 */
- (void)teadsNativeVideoSkipButtonDidShow:(TeadsNativeVideo *)nativeVideo;
  ```