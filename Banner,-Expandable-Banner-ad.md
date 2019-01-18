
`LoopMeBanner` class provides facilities to display a custom size ads during natural transition points in your application.

* Update `AndroidManifest.xml`, set attribute `hardwareAccelerated` to `true`
```xml
<activity android:name="ActivityWhereBannerLocated" android:hardwareAccelerated="true"/>
```
* Add `FrameLayout` in layout xml (<b>NOTE:</b> `LoopMeBannerView.class` is deprecated)
```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:id="@+id/container"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
    <FrameLayout
        android:id="@+id/video_ad_spot"
        android:layout_width="300dp"
        android:layout_height="250dp"
        android:layout_centerHorizontal="true" />
</RelativeLayout>
```
<b>NOTE:</b> There are constraints about FrameLayout size. Please set `FrameLayout width` and `height` to: <br/>
* `320dp` and `50dp` in case of `Expandable` banner.
* `300dp` and `250dp` in another cases such as for `RichMedia Ad`, `Image` and `Video`.<br/>

 **`LoopMeBanner` Initialization.**
 **NOTE:** `getInstance` call will return `null` if your app's minSdk < 21. *Make sure your app code is aware of that.*
```java
public class SimpleBannerActivity extends AppCompatActivity implements LoopMeBanner.Listener {

    private LoopMeBanner mBanner;
    private FrameLayout mAdSpace;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        //some code

        mAdSpace = (FrameLayout) findViewById(R.id.video_ad_spot);

        mBanner = LoopMeBanner.getInstance(YOUR_APPKEY, this);
        mBanner.setListener(this);
        mBanner.bindView(mAdSpace);
        mBanner.load();
    }

    @Override
    protected void onPause() {
        mBanner.pause();
        super.onPause();
    }

    @Override
    protected void onResume() {
        mBanner.resume();
        super.onResume();
    }

    @Override
    public void onBackPressed() {
        mBanner.destroy();
        super.onBackPressed();
    }
}
```
* Display banner
<br><b>NOTE:</b> This method should be triggered after receive `onLoopMeBannerLoadSuccess()` notification.
```java
    mBanner.show();
```

* `LoopMeBanner` notifications

Implement `LoopMeBanner.Listener` in order to receive notifications during the loading/displaying ad processes, that you can use to trigger subsequent in-app events:
 * `onLoopMeBannerLoadSuccess`: triggered when banner has been loaded
 * `onLoopMeBannerLoadFail`: triggered when banner failed to load the ad content
 * `onLoopMeBannerShow`: triggered when banner appeared on the screen
 * `onLoopMeBannerHide`: triggered when banner disappeared from the screen
 * `onLoopMeBannerVideoDidReachEnd`: triggered when video in banner has been completely watched
 * `onLoopMeBannerClicked`: triggered when banner was clicked
 * `onLoopMeBannerExpired`: triggered when banner is expired, it is recommended to re-load
 * `onLoopMeBannerLeaveApp`: triggered if SDK initiated app switching. E.g after click on ad user is redirected to market (or any other native app)

<br/>**For testing purposes you can use next app keys:** 
<br/> `Image` banner ad `300x250` - **c86c5dc282** 
<br/> `Expandable` banner `320x50` - **15ddef01d6**