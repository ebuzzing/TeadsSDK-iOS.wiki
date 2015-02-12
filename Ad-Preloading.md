##TeadsAdFactory

- [Teads Ad Factory Implementation](#teads-ad-factory-implementation)
  - [Native video ad preloading](#native-video-ad-preloading)
  - [Fullscreen video ad preloading](#fullscreen-video-ad-preloading)
- [Receiving Teads Ad Factory Delegate Callbacks](#receiving-teads-ad-factory-delegate-callbacks)

Teads SDK offers you the possibility to preload ads whenever you want, and use them anytime you want.

####Teads Ad Factory Implementation :

<u>Implementation in your **.h file**</u>

```objective-c  
#import <TeadsSDK/TeadsAdFactory.h>

@interface MyViewController : UIViewController <TeadsAdFactoryDelegate>

@end
```

<u>Implementation in your **.m file**</u>

```objective-c 
-(void)viewDidLoad {
  // ... your other -viewDidLoad code ..
  
  [TeadsAdFactory setDelegate:self];

  [TeadsAdFactory loadNativeVideoAdWithPid:@"YOUR_PLACEMENT_ID"];  
}
```

####Native video ad preloading

To preload a native video ad, do the following call :

```objective-c 
[TeadsAdFactory loadNativeVideoAdWithPid:@"YOUR_PLACEMENT_ID"];  
```


####Fullscreen video ad preloading

To preload a fullscreen ad, do the following call :

```objective-c 
[TeadsAdFactory loadFullscreenAdWithPid:@"YOUR_PLACEMENT_ID"];  
```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

####Receiving Teads Ad Factory Delegate Callbacks

```objective-c 
#pragma mark - TeadsAdFactoryDelegate delegates

/**
 * AdVideo Failed to Load Creative
 */
-(void)teadsAdType:(TeadsAdType)type withPid:(NSString *)pid didFailLoading:(TeadsError *)error {

}

/**
 * AdVideo Will Load (loading)
 */
-(void)teadsAdType:(TeadsAdType)type willLoad:(NSString *)pid {
    
}

/**
 * AdVideo Did Load (loaded successfully)
 */
-(void)teadsAdType:(TeadsAdType)type didLoad:(NSString *)pid {
    NSLog(@"Ad with pid %@ did load", pid);
}

/**
 * AdVideo Was Consumed (displayed and closed)
 */
-(void)teadsAdType:(TeadsAdType)type wasConsumed:(NSString *)pid {
    NSLog(@"Ad with pid %@ was consumed", pid);
}

/**
 * AdVideo Did Expire (Ad time to live in cache has expired)
 */
- (void)teadsAdType:(TeadsAdType)type DidExpire:(NSString *)pid {
    NSLog(@"Ad with pid %@ expired", pid);
}
```