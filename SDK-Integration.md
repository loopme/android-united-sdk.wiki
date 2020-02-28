### SDK v8.0.0 integration breaking changes
- AndroidX migration. See https://developer.android.com/jetpack/androidx/migrate for more information
- specify the `sourceCompatibility` and `targetCompatibility` for `compileOptions` scope in your module's `build.gradle` file as below to prevent compilation errors with [android-browser-helper](https://github.com/GoogleChrome/android-browser-helper):
```
   android {
      ...
      compileOptions {
         sourceCompatibility = JavaVersion.VERSION_1_7
         targetCompatibility = JavaVersion.VERSION_1_8
      }
   }
```
### LoopMe SDK Bintray repository
LoopMe SDK is available as an AAR via jCenter.<br>
To use it, add the following to your `build.gradle` file:<br>

```
    repositories { 
        jcenter () 
        maven {
            url 'https://dl.bintray.com/loopme/maven'
        }
    }
```

```
    dependencies { implementation 'com.loopme:loopme-sdk:7.0.1' }
```

An appKey is required to use the `loopme-sdk`. The appKey uniquely identifies your app to the LoopMe ad network. (Example appKey: 7643ba4d53.) To get an appKey visit the [LoopMe Dashboard](https://brand.loopme.com/), and follow [instruction](https://docs.google.com/document/d/1mXoWMVMvrfd5URvpWfCnFt89uL96PgT7usisCTa1K34/edit#).

<b>Note</b>: For testing purposes better to use pre-installed app keys:<br>
For interstitial - `LoopMeInterstitial.TEST_PORT_INTERSTITIAL` and `LoopMeInterstitial.TEST_LAND_INTERSTITIAL`<br>
For banner and native video - `LoopMeBanner.TEST_MPU_BANNER`

Then if everything is ok, you can change pre-installed app key to your real app key.
Integration instructions for different ad types (Image / Rich media / Video / 360 video) are same.

Now it's time to [initialize LoopMe SDK](./Initialization).