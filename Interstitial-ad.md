* Init and load. **NOTE:** `getInstance` call will return `null` if your app's minSdk < 21. *Make sure your app code is aware of that.*
```java
public class YourActivity extends Activity implements LoopMeInterstitial.Listener {
  
  private LoopMeInterstitial mInterstitial;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);

	mInterstitial = LoopMeInterstitial.getInstance(YOUR_APPKEY, this);
	mInterstitial.setListener(this);
	
	mInterstitial.load();
  }
}
```

* Show interstitial ads

Displaying the `LoopMeInterstitial` can be user-initiated (e.g press on button) or publisher-initiated (e.g. end of game level)<br>
<b>NOTE:</b> This method should be triggered after receive `onLoopMeInterstitialLoadSuccess()` notification.
```java
  mInterstitial.show();
```

* Destroy interstitial

Destroy when it is no longer needed to clean up resources.
```java
  mInterstitial.destroy();
```

* Interstitial notifications

Implement `LoopMeInterstitial.Listener` in order to receive notifications during the loading/displaying ad processes, that you can use to trigger subsequent in-app events:
 * `onLoopMeInterstitialLoadSuccess`: triggered when interstitial has been loaded the ad content
 * `onLoopMeInterstitialLoadFail`: triggered when interstitial failed to load the ad content
 * `onLoopMeInterstitialShow`: triggered when interstitial ad appeared on the screen
 * `onLoopMeInterstitialHide`: triggered when interstitial ad disappeared from the screen
 * `onLoopMeInterstitialVideoDidReachEnd`: triggered when interstitial video ad has been completely watched
 * `onLoopMeInterstitialClicked`: triggered when interstitial ad was clicked
 * `onLoopMeInterstitialExpired`: triggered when interstitial ad is expired, it is recommended to re-load

<br/> **For testing purposes you can use next app keys:**
<br/> Portrait video ad -  **test_interstitial_p** 
<br/> Landscape video ad - **test_interstitial_l** 