If you want to have more controls of the camera or change your source of input (e.g. video processing). You can integrate with the low-level SDK which does not contains the camera module and expose the interfaces for bitmap and frame byte array processing.

# 1 Include dependencies

## 1.1 Request the access to the SDK and activation token. The package file will be like:

`videtection-sdk-android-x.x.x.aar`

## 1.2 put the local library file in ../libs folder of your project

## 1.3 add below dependency in your project gradle file

```groovy
implementation fileTree(dir: 'libs', include: ['*.jar', '*.aar'])
```

# 2 Initialization

When the application start, call the following method to initialize the SDK:

```java

ViDetectionSDKManager.getInstance().initWithToken(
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

## 3.1 single bitmap image as source for detection

```java
List<ViBoundingBox> detectedBox = detect(bitmap);
```

|Parameter Name   |Type   |Description   |
|---|---|---|
|bitmap   |Bitmap    |image bitmap   |


## 3.2 camera frame as source for detection

```java

List<ViBoundingBox> detectedBox = detectFrame(frame, width, height, rotate);

```

|Parameter Name   |Type   |Description   |
|---|---|---|
|frame   |byte[]    |camera frame input   |
|width   |int    |frame width  |
|height  |int    |frame height   |
|rotate  |int    |orientation   |

## 3.3 config ignored categories

During initializing, you can provide a list of categories for the tag_group that you want the detection algorithms to ignore:

```java

List<String> ignoredCategoryForTestTagGroup = new ArrayList<>(Arrays.asList("bag"));
Map<String, List<String>> ignoredCategories = new HashMap<>();
ignoredCategories.put("general_product", ignoredCategoryForTestTagGroup);

ViDetectionSDKManager.getInstance()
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

Current supported tag_group and list of categories:

**general_product**

```
bag
belt
bottle
bottom
dress
ethnic_wear
eyewear
furniture
gloves
headwear
jewelry
onepiece
outerwear
package
product_item
scarf
shoe
skirt
swimwear
tie
top
underwear_bottom
underwear_top
watch
```