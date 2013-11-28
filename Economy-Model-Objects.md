*cocos2dx-store* uses modelV3 which is a complete data model implementation for virtual economies. We intend to provide you with objects that support your every need and will make it easier for you to handle virtual items and virtual economy processes.

## [Virtual Items](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/CCVirtualItem.h)

Almost every entity in your virtual economy will be a `CCVirtualItem`. There are many types of virtual items and you can select the ones that fit your needs. Each one of the various types inherits from `CCVirtualItem` and adds its own behavior on top of it.

Among other features, all `CCVirtualItem`s (Goods, Packs, Currencies, etc.) have 2 functions to help you easily interact with them: `give()` and `take()`. Use these functions to give your users (or take away from them) a specific amount of a said `CCVirtualItem`. (You can also use StoreInventory for this purpose... both ways will work.)

### CCVirtualItem Members:

**name** and **description** are pretty obvious.

**itemId** - Every `CCVirtualItem` has an itemId. This is a unique string that we use to identify between the different `CCVirtualItem`s. Don't be confused, this has nothing to do with Google's productId. We'll get to that when we talk about `CCMarketItem`.

### _[CCPurchasableVirtualItem](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/CCPurchasableVirtualItem.h)_

Not all `CCVirtualItem`s you can actually purchase. For example, a `CCVirtualCurrency` is not purchasable but a `CCVirtualCurrencyPack` is. `CCPurchasableVirtualItems` has the function `buy` that makes the actual purchase using the provided `CCPurchaseType`.

#### CCPurchasableVirtualItem Members:

**purchaseType**  - defined the way the CCPurchasableVirtualItem is purchased.

## [CCPurchaseTypes](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/PurchaseTypes/CCPurchaseType.h)

How can one talk about `CCPurchasableVirtualItems` without menthioning `CCPurchaseTypes`. We wanted to provide game devs with multiple purchase types. When we first implemented modelV3 we added 2 purchase types and we're going to add more options from time to type.

#### [CCPurchaseWithMarket](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/PurchaseTypes/CCPurchaseWithMarket.h)  (_extends PurchaseType_)

This kind of `CCPurchaseType` should be attached to `CCPurchasableVirtualItem`s that you want to be purchased with Google Play.

When you create a new `CCPurchaseWithMarket`, you need to provide an associated `CCMarketItem` which contains a price and the productId you defined in Google Play. You have to define the associated `CCVirtualItem` in [Google Play Developer Console](https://play.google.com/apps/publish) or in [iTunes Connect](https://itunesconnect.apple.com) and provide cocos2dx-store with the same product id.

#### [PurchaseWithVirtualItem](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/PurchaseTypes/CCPurchaseWithVirtualItem.h)  (_extends PurchaseType_)

One of the main differences in modelV3 is that it introduces the notion that every `CCPurchasableVirtualItem`s can be purchased by any `CCVirtualItem`. When `CCPurchaseWithVirtualItem` is attached to a `CCPurchasableVirtualItem` it allows just that.

`CCPurchaseWithVirtualItem` is instantiated with the target virtual item and with the amount that you consider the value of the associated `CCPurchasableVirtualItems`.

## [CCVirtualCurrency](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualCurrencies/CCVirtualCurrency.h)

Every game has at least one `CCVirtualCurrency` and some have even more than one. Use the `CCVirtualCurrency` class to represent your game's virtual currency.

### _[VirtualCurrencyPack](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualCurrencies/CCVirtualCurrencyPack.h)_

In game stores, you never buy just a "Gold Coin" or a "Muffin". You actually always buy a pack of the game's virtual currency. `CCVirtualCurrencyPack` represents exactly that: a pack of `CCVirtualCurrency`. 

`CCVirtualCurrencyPack` is a `CCPurchasableVirtualItem` and because of that, your users will be able to buy it according to the `CCPurchaseType` that you'll define.

## [Virtual Goods](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualGoods/CCVirtualGood.h)

`CCVirtualGoods` are the heart of every virtual economy. These are the game objects you want to sell in your game's store. When we worked on modelV3, we realized that there are many possible virtual economies and thus that differ in the types of `CCVirtualGood`s in them. So, in modelV3 we also introduced those types of `CCVirtualGood`s so everyone will be able to create his own custom virtual economy that fits his game specific needs. The types of `CCVirtualGood`s are: "Single Use", "Lifetime", "Equippable", "Single Use Pack" and "Upgrade".

Every virtual good is a `CCPurchasableVirtualItem`. You can buy it with another `CCVirtualItem` or in through the device's market as described above.

### [CCSingleUseVG](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualGoods/CCSingleUseVG.h)

The most basic and common kind of a `CCVirtualGood` is `CCSingleUseVG`. `CCSingleUseVG` is a `CCVirtualGood` your users can buy multiple times and use multiple time. No limits!

The `CCSingleUseVG`'s characteristics are:  
1. Can be purchased unlimited number of times.  
1. Has a balance and saved in the database. Its balance goes up when you "give" it or "buy" it.

**Usage Examples:** 'Hat', 'Sword'

### [CCSingleUsePackVG](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualGoods/CCSingleUsePackVG.h)

Sometimes, you want to to sell packs of `CCSingleUseVGs`. To support these cases, we've created `CCSingleUsePackVG`. `CCSingleUsePackVG`s are just bundles of `CCSingleUseVG`s. 

The `CCSingleUsePackVG`'s characteristics are:  
1. Can be purchased unlimited number of times.  
2. Doesn't Have a balance in the database. The `CCSingleUseVG` there's associated with this pack has its own balance. When your users buy a `CCSingleUsePackVG`, the balance of the associated `CCSingleUseVG` goes up in the amount you defined for the pack (in the code: mGoodAmount).

**Usage Examples:** 'Box Of Chocolates', '10 Swords'


### [CCLifetimeVG](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualGoods/CCLifetimeVG.h)

Who wouldn't want to live forever? When you define a `CCLifetimeVG` you give him eternal life. How amazing is that?
A `CCLifetimeVG` is allows you to offer `CCVirtualGood`s that are bought only once and kept forever.

The `CCLifetimeVG`'s characteristics are:  
1. Can only be purchased once.  
2. Your users can't have more than one of this item. In other words, `(0 <= [CCLifetimeVG's balance] <= 1) == true`.

**Example usage:** 'No Ads', 'Double Coins'

### [CCEquippableVG](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualGoods/CCEquippableVG.h)

An `CCEquippableVG` is a special type of `CCLifetimeVG`. In addition to the fact that `CCEquippableVG` can be purchased once, it can also be equipped by your users. Equipping means that the user decides to currently use a specific `CCEquippableVG`.

The `CCEquippableVG`'s characteristics are:  
1. Can be purchased only once.  
1. Can be equipped by the user.  
1. Inherits the definition of `CCLifetimeVG`.

There are 3 ways to equip an `CCEquippableVG`:  
1. **LOCAL**    - The current `CCEquippableVG`'s equipping status doesn't affect any other `CCEquippableVG`.  
1. **CATEGORY** - In the containing category, if this `CCEquippableVG` is equipped, all other `CCEquippableVG`s are unequipped.  
1. **GLOBAL**   - In the whole game, if this `CCEquippableVG` is equipped, all other `CCEquippableVG`s are unequipped.

**Example Usage:**  
* multiple characters (play with a specific character)  
* 'binoculars' (users might only want to take them at night)

### [CCUpgradeVG](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/virtualGoods/CCUpgradeVG.h)

An `CCUpgradeVG` is one VG in a series of `CCUpgradeVG`s that define an upgrade sequence for a given `CCVirtualGood`. The associated `CCVirtualGood` can be any `CCVirtualGood`.

**This type of virtual good is best explained with an example:** Lets say you have a strength attribute to your character in the game and that strength is on the scale 1-5. You want to provide your users with the ability to upgrade that strength. This is what you'll need to create:  
1. `CCSingleUseVG` for 'strength'  
2. `CCUpgradeVG` for strength 'level 1'  
3. `CCUpgradeVG` for strength 'level 2'  
4. `CCUpgradeVG` for strength 'level 3'  
5. `CCUpgradeVG` for strength 'level 4'  
6. `CCUpgradeVG` for strength 'level 5'  

Now, when the user buys this `CCUpgradeVG`, we check and make sure the appropriate conditions are met and buy it for you (which actually means we upgrade the associated `CCVirtualGood`).

The `CCUpgradeVG` characteristics are:  
1. Can be purchased whenever it's not the current upgrade.   
2. Doesn't Have a balance in the database.   


## Other Objects

#### _[CCVirtualCategory](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/CCVirtualCategory.h)_

A `CCVirtualCategory` is used to categorize `CCVirtualGoods`. For Example: Your game can have categories of virtual goods like: "Power Ups", "Fruits", "Swords", "Hats" ...

#### _[CCMarketItem](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/CCMarketItem.h)_

`CCMarketItem` is a representation of an item in Google Play or iTunes Connect. `CCMarketItem` is only used for `CCPurchaseWithMarket` purchase type.

**You have to define `CCMarketItem`s in Google Play and iTunes Connect. Don't forget that.**

#### [CCNonConsumableItem](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/domain/CCNonConsumableItem.h)

A `CCNonConsumableItem` is a representation of a non-consumable item in Google Play or iTunes Connect. These kinds of items are bought by the user once and kept for him forever in Google Play or iTunes.

Don't be confused... this is not a `CCLifetimeVG`. It's just a MANAGED item in Google Play or iTnes. This item will be retrieved when you "restoreTransactions". Soomla creates its own mechanisms to preserve `CCLifetimeVG`s for you.
 
## A word about [CCStoreInfo](https://github.com/soomla/cocos2dx-store/blob/master/Soomla/data/CCStoreInfo.h)

On runtime, `CCStoreInfo` keeps all the virtual items. You can query it for the different virtual items using their `itemIds`.

## Usage Example

See [MuffinRushAssets](https://github.com/soomla/cocos2dx-store-example/blob/master/Classes/MuffinRushAssets.cpp)