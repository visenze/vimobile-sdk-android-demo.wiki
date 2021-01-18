This SDK (`vimobile-detection-camera-x.x.x.aar`) handles on-device detection and camera preview rendering. It encloses the frame processing logic in a background async task and exposes the frame processing handler as an interface to allow customized rendering logic to be implemented. 

If you want to have more control of the camera behavior or to use a different source as the input (e.g. a video source), you can try to integrate with our base SDK which does not have the camera module enclosed. You can find [the integration guide here](https://github.com/visenze/vimobile-sdk-android-demo/wiki/Integrate-with-vimobile-detection-base-SDK-(without-camera-support))

# 1 Include dependencies

## 1.1 Download library

Download the SDK package file (`vimobile-detection-camera-x.x.x.aar`) from our dashboard after you have successfully registered your application.

## 1.2 Config the gradle build file

Place the local library file in the `/libs` folder of your project, and add the following dependency:

```groovy
dependencies {

    // ViSenze lib dependencies
    implementation 'com.visenze:visearch-android:1.3.8'
    implementation fileTree(dir: 'libs', include: ['*.jar', '*.aar'])
    
    ...
}
```

# 2 Integration

## 2.1 Add permissions

Add the following permissions to your `AndroidManifest.xml` file:

```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

## 2.2 Initialization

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

|Parameter Name   |Type   |Description   |
|---|---|---|
|applicationContext   |Context   |Android application Context object   |
|token   |String   |Auth token received after your application registration is successful   |
|callback   |InitWithTokenCallback   |A callback function to indicate whether this inialization was successful, `function(code, message) {}`   |


List of code

|Code   |Message   |Code No.   |
|---|---|---|
|SUCCESS   |Successfully initialize the SDK   |0   |
|ACTIVATE_LICENSE_CONNECT_TO_AUTH_SERVER_FAIL   |Failed to connect to auth server   |100   |
|ACTIVATE_LICENSE_CONNECT_TO_AUTH_SERVER_NOT_AUTH   |Not authorized by the auth server: [reason]  |101   |
|ACTIVATE_LICENSE_DEVICE_INVALID   |Invalid policy, failed to activate the SDK   |102   |
|ACTIVATE_LICENSE_DEVICE_EXPIRED   |License expires, failed to activate the SDK   |103   |
|ACTIVATE_LICENSE_DEVICE_VERSION_NOT_SUPPORT   |Android SDK version is not supported, failed to activate the SDK   |104   |
|LOAD_MODEL_ERROR   |Failed to load model   |900   |


## 2.3 Define the UI element

Place this UI element in the activity layout xml file in which you are going to implement the camera-with-detection feature:

```xml
<com.visenze.videtection.camera.CameraSourcePreview
   android:id="@+id/detection_camera_preview"
   android:layout_width="match_parent"
   android:layout_height="match_parent">

</com.visenze.videtection.camera.CameraSourcePreview>
```
In the activity class, you can reference this element as follows:

```java
private CameraSourcePreview preview = findViewById(R.id.detection_camera_preview);
```

## 2.4 Implement the preview frame processor

`CameraSourcePreview` requires a customized frame processor to handle the detection result rendering. You should create a `CustomizedFrameProcessor` extending `ViFrameProcessor` to customize the UI behaviour:


```java
public class CustomizedFrameProcessor extends ViFrameProcessor {
    @Override
    protected void onSuccess(ViImage image, List<ViBoundingBox> boxes, GraphicOverlay graphicOverlay) {
    }

    @Override
    protected void onFailure() {
    }
}
```

The `onSuccess()` method will output the following information:

|Parameters   |Type   |Description   |
|---|---|---|
|image   |ViImage    |This object contains the output frame data: frame byte array data and meta information   |
|boxes   |List<ViBoundingBox>    |This is the list of detected bounding boxes   |
|graphicOverlay   |GraphicOverlay    |A view which renders a series of custom graphics to be overlaid on top of an associated preview. The creator can add, update, and remove graphics objects, triggering the appropriate drawing and invalidation within the view.   |

Then assign the `CustomizedFrameProcessor` object to the `CameraSourcePreview`:

```java
preview.setFrameProcessor(customizedFrameProcessor);
```

# 3 Supporting Configurations

## 3.1 Handle camera preview state and detection state

The following methods provide control of the camera and should be managed in your application's flow and the activity's lifecycle

```java
// start the camera preview, set startProcessing to true to attach a frame processor to process the preview image data
CameraSourcePreview::start(boolean startProcessing)

// stop camera preview
CameraSourcePreview::stop()

// release camera, should be called in activity onPause method
CameraSourcePreview::release()

// take picture, pictureCallback is the compressed image byte data in JPEG format
CameraSourcePreview::getCameraSource::takePicture(Camera.PictureCallback pictureCallback)

// update flash status
CameraSourcePreview::getCameraSource::updateFlashMode(Camera.Parameters.FLASH_MODE_OFF);

//start or stop detection on the frames
CameraSourcePreview::getCameraSource::startProcessing()
CameraSourcePreview::getCameraSource::stopProcessing()

// get camera rotation
CameraSourcePreview::getCameraSource::getRotation()
```

## 3.2 Config ignored categories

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
ethnic_wear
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

## 3.3 Enable the motion sensor to auto-rotate the detected frame

The detection and search quality will be affected by the orientation of the image. Therefore it is important to get the correct device orientation when processing the frames. If your application does not do it, you can turn on the motion sensor orientation detection provided in the SDK. You can simply do this when you place the camera UI element in the layout xml:

```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:videtection_camera="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:keepScreenOn="true">
    ....

    <com.visenze.videtection.camera.CameraSourcePreview
       android:id="@+id/detection_camera_preview"
       android:layout_width="match_parent"
       android:layout_height="match_parent"
       videtection_camera:sensor_enabled_rotation="true">

    </com.visenze.videtection.camera.CameraSourcePreview>
    ...
```

After turning on the motion sensor, the frames will be automatically rotated to align with the detected orientation of the device to ensure high quality visual detection and search.

## 3.4 Enable obfuscation and config prodguard-rules

If you are building release version of the app, please add the following config in the `prodguard-rule.pro` file in order for the library to function normally:

```
-keep class com.visenze.** { *; }
-keep interface com.visenze.** { *; }
-keep class io.jsonwebtoken.** { *; }
-keep interface io.jsonwebtoken.** { *; }
```
