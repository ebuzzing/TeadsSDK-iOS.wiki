###Summary
- [Native video](#native-video)
  - [Allocate and load a native video](#allocate-and-load-a-native-video)
  - [Track your video ad status](#track-your-video-ad-status)
  - [Pause/resume your video ad](#pauseresume-your-video-ad)
  - [Remove and release resources used by the ad](#remove-and-release-resources-used-by-the-ad)
- [Interstitial (inFlow)](#interstitial-inflow)

###Native video

####Allocate and load a native video

The allocation of an inRead, inBoard or inSwipe should be in `viewDidLoad`, and the `load` call should be placed in `viewWillAppear`

_E.g. inRead implementation in a scrollview_

_(For implementation of all ad formats in other elements, read [[Native video|Native-video]])_

```objective-c
-(void)viewDidLoad {
  // ... your other -viewDidLoad code ..

  // Create the teadsInRead with a PLACEMENT_ID, a UI element after which the inRead will be displayed, a scrollView, a rootViewController and a delegate
  self.teadsInRead = [[TeadsNativeVideo alloc] initInReadWithPlacementId:@"YOUR_PLACEMENT_ID"  afterView:self.labelForVideo scrollView:self.scrollView rootViewController:self delegate:self];
  ...
}

-(void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    // ... your other -viewWillAppear code ..
    [self.teadsInRead load];
}
  ```

**The publisher has the responsibility of the `load` method call: not do to it if the TeadsNativeVideo object is already loaded or presented.**

Depending on your application's view hierarchy, you should test the TeadsNativeVideo object status : read [Track your video ad status](#track-your-video-ad-status) to see a way to do so.

####Track your video ad status

Among other ways, you can declare and use BOOL properties to keep a track of the current status of your ad.

  ```objective-c
@interface MyViewController : UIViewController <TeadsNativeVideoDelegate>

  @property (assign, nonatomic) BOOL videoAdIsPresented;
  @property (assign, nonatomic) BOOL videoAdIsPlaying;

@end
```
  
  And change their value when delegate methods are triggered

  ```objective-c
#pragma mark - TeadsNativeVideoDelegate

- (void)teadsNativeVideoDidLoad:(TeadsNativeVideo *)nativeVideo {
      self.videoIsPresented = YES;
}

- (void)teadsNativeVideoDidDismiss:(TeadsNativeVideo *)nativeVideo {
      self.videoIsPresented = NO;
}

- (void)teadsNativeVideoDidStart:(TeadsNativeVideo *)nativeVideo {
      self.videoIsPlaying = YES;
}

- (void)teadsNativeVideoDidStop:(TeadsNativeVideo *)nativeVideo {
      self.videoIsPlaying = NO;
}

- (void)teadsNativeVideoDidPause:(TeadsNativeVideo *)nativeVideo {
      self.videoIsPlaying = NO;
}

- (void)teadsNativeVideoDidResume:(TeadsNativeVideo *)nativeVideo {
      self.videoIsPlaying = YES;
}
```

####Pause/resume your video ad

* To suspend the video ad playback call `requestPause` method. 
Here the inRead play will be suspended when the view will disappear.
    ```objective-c
-(void)viewWillDisappear:(BOOL)animated {
      [super viewWillDisappear:animated];
      // ... your other -viewWillDisappear code ..

      [self.teadsInRead requestPause];
}
```

* To resume the playback of your video ad, call `requestPlay` method
Here the inRead play will resume when the view has appeared.

  _Prerequisite : `[self.teadsInRead load]` must have been called in a previous state of your view controller._
  ```objective-c
-(void)viewDidAppear:(BOOL)animated {
      [super viewDidAppear:animated];
      // ... your other -viewDidAppear code ..

      [self.teadsInRead requestPlay];
}
```

####Remove and release resources used by the ad

* For a simple removal of an ad, call `clean` method from the controller : 

  ```objective-c 
[self.teadsInRead clean]
```

* If a new view (e.g. a browser), resulting from an action on the ad, has been presented, to close the new view and remove the ad video, call `cleanWithViewController:` method  from the controller :

  ```objective-c 
[self.teadsInRead cleanWithViewController:self]
```

###Interstitial (inFlow)