We wanted to create the best in-game store experience for game devs so we took special care of basic store operations every game developer needs. Lets go over the main classes that you might want to know when you handle your virtual economy in your game.

## [CCStoreController](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/CCStoreController.h)

`CCStoreController` holds the basic assets needed to operate the Store. You can use it to purchase products from Google Play or iTunes. This is the only class you need to initialize in order to use the SOOMLA SDK.

In addition to initializing this class, you'll also have to call
`CCStoreController::sharedStoreController()->storeOpening()` and `CCStoreController::sharedStoreController()->storeClosing()` when you open your store's window or close it. These two calls initialize important components that support billing and storage information.

**IMPORTANT:** if you use the [SOOMLA Dashboard](http://dashboard.soom.la/), then DON'T call these 2 functions.

## [CCStoreInventory](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/CCStoreInventory.h)

Don't work too hard. We've created this utility function to help you do your day to day virtual economy operations easily. With `CCStoreInventory` you can give or take items from your users. You can buy items or upgrade them. You can also check their equipping status and change it.

## [CCStoreInfo](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/data/CCStoreInfo.h)

The keeper of all virtual economy model objects. `CCStoreInfo` can be questioned about the existance of `CCVirtualItems` and the associations between them.

`CCStoreInfo` keeps your data in a local database. When your game loads for the first time, the virtual economy's metadata is saved and from that moment on it'll be loaded from the database. If you want to change the metadata, you will have to bump the number in the `getVersion()` function in your [CCIStoreAssets](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/CCIStoreAssets.h) OR you can just delete the game from your device. Think about it when you release updates to your users.


