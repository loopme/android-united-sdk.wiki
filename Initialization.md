1. In your `Activity.onCreate` method add the following lines of code:
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    
    LoopMeSdk.Configuration conf = new LoopMeSdk.Configuration();
    LoopMeSdk.initialize(this, conf, this);
}
``` 

**NOTE:** `LoopMeSdk.initialize()` must be called from the **MAIN thread** only!

2. Implement `LoopMeSdk.LoopMeSdkListener` interface in your `Activity`:
```
public class YourActivity implements LoopMeSdk.LoopMeSdkListener {
    @Override
    public void onSdkInitializationSuccess() {
        // LoopMe SDK initialized.
    }

    @Override
    public void onSdkInitializationFail(int errorCode, String message) {
        // LoopMe SDK failed to initialize.
        switch (errorCode) {
            // Android is under api level 21 (Lollipop 5.0).
            case LoopMeSdk.ERROR_INCOMPATIBLE_ANDROID_API_LEVEL:
                break;
            // Open Measurement SDK failed to initialize.
            case LoopMeSdk.ERROR_OMID_FAILED_TO_INITIALIZE:
                break;
        }
    }
}
```

**NOTE:** if sdk fails to initialize it's up to you what to do next: try to call `LoopMeSdk.initialize()` again or just leave sdk non-initialized.

<h3>Publisher's GDPR consent</h3>

In case you Publisher is willing to ask GDPR consent with your own dialog, pass GDPR consent to `setPublisherConsent` method of `LoopMeSdk.Configuration` object:
```
boolean publisherConsentResult = true;

LoopMeSdk.Configuration conf = new LoopMeSdk.Configuration();
conf.setPublisherConsent(new GdprChecker.PublisherConsent(publisherConsentResult));
```

<h3>Get SDK initialization state</h3>

If you want to know LoopMe sdk's current intialization state call `LoopMeSdk.isInitialized()` method.