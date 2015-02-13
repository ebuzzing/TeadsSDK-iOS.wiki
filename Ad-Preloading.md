##TeadsAdFactory

Teads SDK offers you the possibility to preload ads whenever you want, and use them anytime you want.

- [Restrictions](#restrictions)
- [Teads Ad Factory Implementation](#teads-ad-factory-implementation)
  - [Native video ad preloading](#native-video-ad-preloading)
  - [Fullscreen video ad preloading](#fullscreen-video-ad-preloading)
- [Show a preloaded video](#show-a-preloaded-video)
  - [Native Video](#native-video)
  - [Fullscreen Video](#fullscreen-video)
- [Receiving Teads Ad Factory Delegate Callbacks](#receiving-teads-ad-factory-delegate-callbacks)

###Restrictions
<u>**Quantity limit**</u>

The limit is up to **5 ad preloaded for each type**. Meaning a maximum of 5 native and 5 fullscreen, until consumation or expiration to add a new one.

<u>**Time limit**</u>

The time limit to use a preloaded video is **5 minutes**. After that ad is removed from SDK caching system, and _teadsAdType:DidExpire:_ delegate method is triggered.

###Teads Ad Factory Implementation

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


###Show a preloaded video

####Native Video

Here comes the magic : <u>you have nothing more than usual to do</u>. 

Just init your native video with your Placement ID, and if you have previously preloaded a native video ad with TeadsAdFactory providing this Placement ID, it will automatically pick it. 

You can then call `load` method of your native video when needed  _(read [[Native video|Native-video]] for native video implementations)_ .

####Fullscreen video

Here comes the magic again : <u>you have nothing more than usual to do</u>.

Just init your fullscreen video with your Placement ID, and if you have previously preloaded a fullscreen video ad with TeadsAdFactory providing this Placement ID, it will automatically pick it. 

You can then call `load` and `show` methods of your fullscreen video when needed  _(read [[Interstitial|Interstitial]] for fullscreen video implementations)_ .


###Receiving Teads Ad Factory Delegate Callbacks

```objective-c 
#pragma mark - TeadsAdFactoryDelegate delegates

/**
 * AdVideo Failed to Load Creative
 */
-(void)teadsAdType:(TeadsAdType)type withPid:(NSString *)pid didFailLoading:(TeadsError *)error {
    NSLog(@"Ad with pid %@ failed loading", pid);
}

/**
 * AdVideo Will Load (loading)
 */
-(void)teadsAdType:(TeadsAdType)type willLoad:(NSString *)pid {
    NSLog(@"Ad with pid %@ will load", pid);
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