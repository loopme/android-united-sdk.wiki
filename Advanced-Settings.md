* <b>Custom GDPR parameter</b><br>
If your application already has the Consent Management Platform (CMP) (Consent Framework) implemented, LoopMe SDK will automatically get consent string from the default storage or you can add GDPR parameter in request by calling:
```java
LoopMeSdk.Configuration conf = new LoopMeSdk.Configuration();
conf.setPublisherConsent(new GdprChecker.PublisherConsent("BO9ZhJEO9ZhJEAAABBENDW-AAAAyPAAA"));
LoopMeSdk.initialize(this, conf, this);
```

* <b>Custom request parameters</b><br>
You can add new parameter(s) in request by calling:
`addCustomParameter(String param, String paramValue)` method from `LoopMeInterstitial` or `LoopMeBanner` instance.

* <b>Clear cache</b><br>
For remove all videos ads from cache call `clearCache()` method from `LoopMeInterstitial` or `LoopMeBanner` instance.

* <b>Check current ad status</b><br>
There are few commands to check current ad status:
`isLoading()`, `isReady()`, `isShowing()`.

* <b>Change cache storage time</b><br>
By default, video files stays in cache during 32 hours. If you need to change it call 
`setVideoCacheTimeInterval(long milliseconds)` value.

* <b>Targeting params</b><br>
Targeting settings include gender, year of birth and keywords. Define it with `setGender(String gender)`, `setYob(int yob)` and `setKeywords(String keywords)` methods from `LoopMeInterstitial` or `LoopMeBanner` instance.
They will be added in ad request.

* <b>Config minimized mode</b><br>
Minimized mode can be configured only for native video ads.
```java
// root_view - the root view in layout
RelativeLayout root = (RelativeLayout) findViewById(R.id.root_view);
MinimizedMode mode = new MinimizedMode(root);
mNativeVideoAdapter.setMinimizedMode(mode);
```
<img src="https://raw.githubusercontent.com/wiki/loopme/android-united-sdk/assets/simple_banner_minimized.gif" alt="Minimized mode" width="128">

* <b>Config preloading settings</b><br>
By default video ad can be loaded only on wi-fi connection. To turn on it also for mobile network you need to call `useMobileNetworkForCaching(true)`

* <b>Merging manifests</b><br>
In case your application supports API version < 19 you should add<br>
`<uses-sdk tools:overrideLibrary="com.loopme"/>`

* <b>ProGuard tool known issue</b><br>
Using ProGuard tool can break LoopMe SDK work. It may look like all works fine in debug mode and stops working in production mode. To avoid of such cases please add these lines in the ProGuard configuration file. Also, in case you integrate LoopMe SDK via mediations make sure they are listed here too. The default recomendation is:
```java
-dontwarn com.loopme.**
-keep class com.loopme.** {
*;

```