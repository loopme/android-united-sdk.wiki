**There are 2 ways**:<br>
1. Download latest version of **[SDK](https://dl.bintray.com/loopme/maven/com/loopme/loopme-sdk/)** ( `loopme-sdk-[version].aar` file) and put it in folder `libs`. <br>
Add dependency to `loopme-sdk` in your project ( `build.gradle` file):<br>

```
    repositories { 
        flatDir { 
	    dirs 'libs' 
	} 
    }
```
```
    dependencies { api ( name: 'loopme-sdk-[version]', ext: 'aar' ) } <br >
```
2. LoopMe SDK is available as an AAR via jCenter.<br>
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
    dependencies { api 'com.loopme:loopme-sdk:[version]@aar' }
```

3. [Initialize LoopMe SDK](./Initialization)

An appKey is required to use the `loopme-sdk`. The appKey uniquely identifies your app to the LoopMe ad network. (Example appKey: 7643ba4d53.) To get an appKey visit the **[LoopMe Dashboard](https://brand.loopme.com/)**, and follow **[instruction](https://docs.google.com/document/d/1mXoWMVMvrfd5URvpWfCnFt89uL96PgT7usisCTa1K34/edit#)**. <br>

<b>Note</b>: For testing purposes better to use pre-installed app keys:<br>
For interstitial - `LoopMeInterstitial.TEST_PORT_INTERSTITIAL` and `LoopMeInterstitial.TEST_LAND_INTERSTITIAL`<br>
For banner and native video - `LoopMeBanner.TEST_MPU_BANNER`
<br><br>Then if everything is ok, you can change pre-installed app key to your real app key.
<br>Integration instructions for different ad types (Image / Rich media / Video / 360 video) are same.