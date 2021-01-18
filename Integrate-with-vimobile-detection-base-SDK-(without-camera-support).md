If you want to have more control of the camera or change your source of input (e.g. video processing), you can integrate with the low-level SDK which does not contain the camera module. Instead, it exposes the interfaces for bitmap and frame byte array processing.

# 1 Include dependencies

## 1.1 Request access to the SDK and the activation token. The package file will look like this:

`vimobile-detection-base-x.x.x.aar`

## 1.2 Put the local library file in the `../libs` folder of your project

## 1.3 Add the following dependency to your project's gradle file

```groovy
implementation fileTree(dir: 'libs', include: ['*.jar', '*.aar'])
```

# 2 Initialization

When the application starts, call the following method to initialize the SDK:

```java

ViMobileSDKManager.getInstance().initWithToken(
        applicationContext, "token", 
        (code, message) -> {
            if (code != Code.SUCCESS.getCode()) {
                Log.d(TAG, "failed to init sdk: " + message);
            } else {
                Log.d(TAG, "successfully authenticated and initalized");
            }
        }
);

```

# 3 Interface Specs

## 3.1 Single bitmap image as source for detection

```java
List<ViBoundingBox> detectedBox = detect(bitmap);
```

|Parameter Name   |Type   |Description   |
|---|---|---|
|bitmap   |Bitmap    |Image bitmap   |


## 3.2 Camera frame as source for detection

```java

List<ViBoundingBox> detectedBox = detectFrame(frame, width, height, rotate);

```

|Parameter Name   |Type   |Description   |
|---|---|---|
|frame   |byte[]    |Camera frame input   |
|width   |int    |Frame width  |
|height  |int    |Frame height   |
|rotate  |int    |Orientation   |

The detection and search quality will be affected by the orientation of the image. Therefore it is important to get the correct image orientation when processing the frames. You can utilize the motion sensor to get the device orientation if your application has not done it yet. 

## 3.3 Config ignored categories

During initialization, you can provide a list of categories for the model that you want the detection algorithms to ignore:

```java

List<String> ignoredCategoryForTestTagGroup = new ArrayList<>(Arrays.asList("bag"));
Map<String, List<String>> ignoredCategories = new HashMap<>();
ignoredCategories.put("general_product", ignoredCategoryForTestTagGroup);

ViMobileSDKManager.getInstance()
        .setIgnoredCategory(ignoredCategories)
        .initWithToken(applicationContext, "token",
        (code, message) -> {
            if (code != Code.SUCCESS.getCode()) {
                Log.d(TAG, "failed to init sdk: " + message);
            } else {
                Log.d(TAG, "successfully authenticated and initalized");
            }
        }
);

```

Current supported model and list of categories:

**general_product**

```
bag
belt
bottle
bottom
dress
eyewear
furniture
gloves
headwear
jewelry
onepiece
outerwear
package
scarf
shoe
skirt
swimwear
tie
top
underwear_bottom
underwear_top
watch
ethnic_wear (Indian and fusion wear)
product_item (other categories)
```

## 3.4 Enable obfuscation and config prodguard-rules

If you are building release version of the app, please add the following config in the `prodguard-rule.pro` file in order for the library to function normally:

```
-keep class com.visenze.** { *; }
-keep interface com.visenze.** { *; }
-keep class io.jsonwebtoken.** { *; }
-keep interface io.jsonwebtoken.** { *; }
```