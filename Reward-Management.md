Teads SDK provides a simple way to deal with rewarded (incentivized) video ads. 
Publishers can reward gamers who watch an ad with extra virtual currency for example. Or watching a video can give users access to a specific area of your app.

The reward occurs during the view of the interstitial ad, when a specific cue-point of the video is reached. The cue-point is defined on Teads’ Ad Server and depends on the campaign. As soon as the cue-point is reached, a callback occurs to inform the developer of the outcome : 

There are two ways to reward users : 
  * Simple direct native reward callback
  * Server-to-server reward callback

###Simple direct native callback (client-side, inside the SDK)

When you want the view to be rewarded, you have to use ```setRewardEnabled``` method before calling the ```load``` method.  

  ```objective-c
// Create the TeadsInterstitial with a PLACEMENT_ID, a frame, a rootViewController and a delegate
self.teadsInterstitialViewController = [[TeadsInterstitial alloc] initWithPlacementId:@"YOUR_PLACEMENT_ID" frame:bannerFrame rootViewController:self delegate:self];
  
[self.teadsInterstitial setRewardEnabled:YES];
  ```

*(see [[Placement ID(s) Registration|Placement-IDs-Registration]] for more info about “YOUR_PLACEMENT_ID”)*

```Load``` and ```show``` the interstitial like described in [[previous paragraph|Interstitial]]. 

When the user watch the video, the ```teadsInterstitialRewardUnlocked``` callback will be fired on the delegate when “view completion” is reached :

  ```objective-c
-(void)teadsInterstitialRewardUnlocked:(TeadsInterstitial *)interstitial {
  NSLog(@"Reward unlocked!");
}
  ```


### Server-to-server callback (server-side)

If you need a more secure way to receive reward callbacks, we have a server-to-server callback system. For that purpose, you will need to contact our support team.

We will need a few parameters that will be stored on our server:

* A main callback URL (mandatory)
* A secret key (mandatory, used for sha256 encryption)
* A debug callback URL (optional, used for your tests)
* A reward ID (optional, used to identify the type of reward on your side)
* A quantity (optional, used to identify the amount on your side)
 
Then, you have to set some user-specific reward information: 

  ```objective-c 
/**
* Set the reward parameters. Only in case of server to
* server callbacks.
* @param userId the publisher's user id
* @param debug true if the publisher's debug url should be used
*/

- (void)setRewardInfo:(NSString*)userId withDebug:(BOOL)debug;
  ```

You specify :

* a userId : a string containing an identifier or anything allowing you to know who is the user to reward 
* debug :  a boolean to specify if we should call the debug url or the main url. 


  ```objective-c 
[self.teadsInterstitial setRewardEnabled:YES];
[self.teadsInterstitial setRewardInfo:@"user-123" withDebug:YES];
  ```

Once the reward is unlocked, our server will call the right url with parameters as follows :

#### Callback URL Examples:
> If the “debug” parameter of ```setRewardEnabled``` is set to ```YES``` :
>  
> *http://callback.server.com/reward_test.do?uid=%{udid}&sub_id=%{sub_id}&time=%{time}&reward_id=%{reward_id}&quantity=%{quantity}&sig=%{sig}*
> 
> if not : 
> 
> *http://callback.server.com/reward.do?uid=%{udid}&sub_id=%{sub_id}&time=%{time}&reward_id=%{reward_id}&quantity=%{quantity}&sig=%{sig}*
> 
> * "uid" = user_id received from the sdk (here : “user-123”)
> * "sub_id" = transaction id generated on our server
> * "time" = timestamp 
> * "reward_id" = the type of reward (“tokens”, “coins”, “credit”, “extra-life”, …)
> * "quantity" = an integer number denoting the number of reward units to be granted to the user ("1", “2”, …) 
> * "sig" = sha256("uid" + "sub_id" + "time" + "quantity" + "reward_id" + "secret_key")

#### Callback URL Security

Because Teads cares about transactions security, a *sub_id* and a *timestamp* are generated on our server to avoid the same callback URL to be called twice using a man-in-the-middle attack. The *sig* parameter consists of sha256 encryption of all parameters.

[[Contacts and useful information|Contacts-and-useful-information]]
