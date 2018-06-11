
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
  private NativeVideoAdapter mNativeVideoAdapter;
  private String mAppKey = YOUR_APPKEY;

  @Override
  protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
  
  	//...
  	
	YourCustomAdapter adapter = new YourCustomAdapter(this, mList);

        //Init LoopMe adapter
        mNativeVideoAdapter = new NativeVideoAdapter(adapter, this, recyclerView);
        mNativeVideoAdapter.putAdWithAppKeyToPosition(mAppKey, 1);
        mNativeVideoAdapter.setAdListener(this);
        NativeVideoBinder binder = new NativeVideoBinder.Builder(R.layout.list_ad_row)
                .setLoopMeBannerViewId(R.id.lm_banner_view)
                .build();
        mNativeVideoAdapter.setViewBinder(binder);

        mListView.setAdapter(mNativeVideoAdapter);
        mNativeVideoAdapter.loadAds();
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
