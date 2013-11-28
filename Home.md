Welcome to the cocos2dx-store wiki! Here you can find information about how to use SOOMLA's Cocos2d-x framework, and about the framework's various concepts.

# Getting Started
Brief instructions on how to get started with using *cocos2dx-store* can be found in our [README](https://github.com/soomla/cocos2dx-store#getting-started) file, for more detailed instructions, read on.

## Downloading
Make sure you've cloned or downloaded the Cocos2d-x framework, also make sure you're working with version 2.x. Once you've downloaded and extracted the framework, clone *cocos2dx-store* into the extensions directory of the framework.

    $ cd $COCOS2DX_DIR
    $ git clone --recursive git@github.com:soomla/cocos2dx-store.git extensions/cocos2dx-store
*cocos2dx-store* depends on our [fork](https://github.com/vedi/jansson) of the [*jasson*](http://www.digip.org/jansson/) library. Make sure you clone that into the external directory.

    $ cd $COCOS2DX_DIR
    $ git clone git@github.com:vedi/jansson.git

## Integration
Now that you've downloaded everything, it's time to begin integrating *cocos2dx-store* into your project. Different things need to be done depending on the target platform, currently the only supported targets are Android and iOS.

### Android Integration
*cocos2dx-store* is a Cocos2d-x C++ library that communicates with with our [Android library](https://github.com/soomla/android-store) (android-store) through JNI calls. Thus, your project needs to be set up to use *android-store*.

Add the following to your classpath:
* `$COCOS2DX_DIR/extensions/cocos2dx-store/android/src`
* `$COCOS2DX_DIR/extensions/cocos2dx-store/submodules/android-store/SoomlaAndroidStore/src`
* `$COCOS2DX_DIR/extensions/cocos2dx-store/submodules/android-store/SoomlaAndroidStore/libs/square-otto-1.3.2.jar`

In your `Android.mk` file, make sure to declare you are using *cocos2dx-store* as a static library, and import it:

    LOCAL_WHOLE_STATIC_LIBRARIES += cocos2dx_store_static
    $(call import-module, extensions/cocos2dx-store/android/jni)

Finally, in your main Cocos2dxActivity (The one your Cocos2d-x application runs in), call the following in the onCreateView method:

```java
Cocos2dxGLSurfaceView glSurfaceView = new Cocos2dxGLSurfaceView(this);
StoreControllerBridge.setGLView(glSurfaceView);
    
StoreControllerBridge.setActivity(this);
    
SoomlaApp.setExternalContext(getApplicationContext());
```

### iOS Integration
As with Android, *cocos2dx-store* is a Cocos2d-x C++ library that communicates with with our [iOS library](https://github.com/soomla/ios-store) (ios-store). Thus, your project needs to be set up to use *ios-store*.

Add the following directories to your XCode project:
* `$COCOS2DX_DIR/extensions/cocos2dx-store/ios`
* `$COCOS2DX_DIR/extensions/cocos2dx-store/Soomla`
* `$COCOS2DX_DIR/extensions/cocos2dx-store/submodules/ios-store/SoomlaiOSStore`

Also make sure you have these 3 Frameworks linked to your XCode project:
* Security
* StoreKit
* libsqlite3.0.dylib

### Integration with your Cocos2d-x project
Now that you've set up the native frameworks, it's time to begin working with *cocos2dx-store*.

1. To start things off, create your own implementation of `CCIStoreAssets`. This is the class that defines your store's assets. More information on implementing `CCIStoreAssets` can be found [here](about:blank).

1. Now, initialize `CCStoreController` when your application starts up. This is done by passing over an instance of your assets class to `CCStoreController`, and a `CCDictionary` containing various parameters:

    ```cpp
    CCDictionary *storeParams = CCDictionary::create();
    storeParams->
        setObject(CCString::create("<SOOMLA Secret>"), "soomSec");
    storeParams->
        setObject(CCString::create("<Custom Secret>"), "customSecret");
    #if (CC_TARGET_PLATFORM == CC_PLATFORM_ANDROID)
    storeParams->
        setObject(CCString::create("<Android Public Key>"), "androidPublicKey");
    #endif
    
    soomla::CCStoreController::createShared(<YourAssetsClass>::create(), storeParams);
    ```
    * `Soomla Secret`: a primary encryption key for your application's store data. Choose it wisely, once set, it cannot be changed.
    * `Custom Secret`: a secondary encryption key, this also can't be changed.
    * `Android Public Key`: the public key you received from the Google Play Developer Console.

1. Whenever you open or close the store scene, you need to notify `CCStoreController` that the store is opening or closing. This done using the `storeOpening()` and `storeClosing()` methods:
```cpp
/* Before showing the store scene */
soomla::CCStoreController::sharedStoreController()->storeOpening();
CCDirector::sharedDirector()->replaceScene(storeScene);

/* Before hiding the store scene */
soomla::CCStoreController::sharedStoreController()->storeClosing();
CCDirector::sharedDirector()->replaceScene(storeScene);
```

# Concepts

* [CCIStoreAssets](https://github.com/soomla/android-store/wiki/IStoreAssets)
* [Economy Model Objects](https://github.com/soomla/android-store/wiki/Economy-Model-Objects)
* [Storage & Meta-Data](https://github.com/soomla/android-store/blob/master/README.md#storage--meta-data)
* [Handling Store Operations](https://github.com/soomla/android-store/wiki/Handling-Store-Operations)

# Storefronts

Storefronts are a separate project, they are rich and powerful HTML5 and Javascript-based stores generated and updated in real time. They are edited in our Dashboard and pushed to devices automatically.

Read more about Storefronts [here](http://dashboard.soom.la).

# Bug Reports and Contributions

We are continuously striving to make this project better. If you find any error or want to offer new features we'll be happy if you open an issue or contribute code.

Also, you can contact us by email (support@soom.la) or post on our [Facebook page](https://www.facebook.com/The-SOOMLA-Project).