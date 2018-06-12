
* Update `AndroidManifest.xml`, set attribute `hardwareAccelerated` to `true`
```xml
<activity android:name="ActivityWhereBannerLocated" android:hardwareAccelerated="true"/>
```
* Create xml layout for ad (<b>NOTE:</b> `LoopMeBannerView.class` is deprecated)
<br/>in `list_ad_row.xml`
```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <FrameLayout
        android:id="@+id/lm_banner_view"
        android:layout_width="300dp"
        android:layout_height="250dp"
        android:layout_centerHorizontal="true"/>
</RelativeLayout>
```

* Init `NativeVideoAdapter`
<br>In case of integration in `RecyclerView`, you need to use `NativeVideoRecyclerAdapter` class.

```java
public class YourActivity extends Activity implements LoopMeBanner.Listener {
  
  private RecyclerView recyclerView;
  private NativeVideoRecyclerAdapter mNativeVideoRecyclerAdapter;
  private String mAppKey = YOUR_APPKEY;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
  
  	//...
  	
	YourCustomAdapter adapter = new YourCustomAdapter(this, mList);

        //Init LoopMe adapter
        mNativeVideoRecyclerAdapter = new NativeVideoRecyclerAdapter(adapter, this, recyclerView);
        mNativeVideoRecyclerAdapter.putAdWithAppKeyToPosition(mAppKey, 1);
        mNativeVideoRecyclerAdapter.setAdListener(this);
        NativeVideoBinder binder = new NativeVideoBinder.Builder(R.layout.list_ad_row)
                .setLoopMeBannerViewId(R.id.lm_banner_view)
                .build();
        mNativeVideoRecyclerAdapter.setViewBinder(binder);
        recyclerView.setAdapter(mNativeVideoRecyclerAdapter);
    
        // Here goes code for configuring minimized mode (Optional, see below)
   
        recyclerView.setAdapter(mNativeVideoRecyclerAdapter);
        mNativeVideoRecyclerAdapter.setListener(this);
        mNativeVideoRecyclerAdapter.loadAds();
  }
  
  @Override
    protected void onPause() {
        super.onPause();
        mNativeVideoAdapter.onPause();
    }

    @Override
    protected void onResume() {
        super.onResume();
        mNativeVideoAdapter.onResume();
    }

    @Override
    public void onBackPressed() {
        mNativeVideoAdapter.destroy();
        super.onBackPressed();
    }
}
```
Ad will be shown automaticly after load complete. 
<br/> If you would like to achieve **[Minimized mode behaviour (like hovering video)](https://github.com/loopme/android-united-sdk/wiki/Features)** for banner add next sample of code before loading ad:
```
   RelativeLayout root = (RelativeLayout) view.findViewById(R.id.recycler_root_view);
   MinimizedMode mode = new MinimizedMode(root, recyclerView);
   mNativeVideoRecyclerAdapter.setMinimizedMode(mode);
```

