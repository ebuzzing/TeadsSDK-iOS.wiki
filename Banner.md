The inline banner, as its name suggests, is fully integrated with the application’s UI elements. Naturally, it is the responsability of the pusblisher to provide an ad container with the right size.

### Display a Banner 

Import the ```TeadsBanner.h``` header file in your view controller's header file :

  ```objective-c
#import <TeadsSDK/TeadsBanner.h>
  ```

Declare that your view controller implements the TeadsBannerDelegate protocol :
  ```objective-c
@interface MyViewController : UIViewController <TeadsBannerDelegate>
  ```
Declare  a ```TeadsBanner *teadsBanner``` property :
  ```objective-c
@property (nonatomic, strong) TeadsBanner *teadsBanner;
  ```
Then, add the following code to your view controller's viewDidLoad method : 

  ```objective-c
-(void)viewDidLoad{

  // ... your other -viewDidLoad code ..

  // Create the TeadsBanner with a PLACEMENT_ID, a frame, a rootViewController and a delegate
  self.teadsBanner = [[TeadsBanner alloc] initInlineWithPlacementId:@"YOUR_PLACEMENT_ID" placeholderView:self.bannerPlaceholderView rootViewController:self delegate:self];

  // Call the load method to load the content of the ad inside the container
  [self.teadsBanner load];
  ...
  ```
*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

If your app is Universal, you can use the preprocessor macro ```UI_USER_INTERFACE_IDIOM()``` to use the right #define according to the device type.

If you want to hide the banner during the load time, you will need to hide the ad container and then unhide it when the load succeed (see the delegate callbacks section below)

### Receiving Banner Delegate Callbacks

TeadsBannerDelegate includes a variety of optional callbacks that you may choose to implement in your view controller. Using these delegate methods, you can be notified of events such as when an ad has successfully loaded, or when the ad is about to present or dismiss a modal view.

  ```objective-c
#pragma mark - TeadsBannerDelegate

@optional

/**
 * Banner Failed to Load
 *
 * @param banner    : the teadsBanner object
 * @param error     : the teadsError object
 */
- (void)teadsBanner:(TeadsBanner *)banner didFailLoading:(TeadsError *)error;

/**
 * Banner Will Load (loading)
 *
 * @param banner    : the teadsBanner object
 */
- (void)teadsBannerWillLoad:(TeadsBanner *)banner;

/**
 * Banner Did Load (loaded successfully)
 *
 * @param banner    : the teadsBanner object
 */
- (void)teadsBannerDidLoad:(TeadsBanner *)banner;

/**
 * Banner Will Take Over Fullscreen (expanding)
 *
 * @param banner    : the teadsBanner object
 */
- (void)teadsBannerWillTakeOverFullScreen:(TeadsBanner *)banner;

/**
 * Banner Did Take Over Fullscreen (expanded)
 *
 * @param banner    : the teadsBanner object
 */
- (void)teadsBannerDidTakeOverFullScreen:(TeadsBanner *)banner;

/**
 * Banner Will Dismiss Fullscreen (closing)
 *
 * @param banner    : the teadsBanner object
 */
- (void)teadsBannerWillDismissFullScreen:(TeadsBanner *)banner;

/**
 * Banner Did Dismiss Fullscreen (closed)
 *
 * @param banner    : the teadsBanner object
 */
- (void)teadsBannerDidDismissFullScreen:(TeadsBanner *)banner;
  ```

See also : [[Interstitial (fullscreen)|Interstitial]] format type for a fullscreen ad experience.