This SDK `videtection-sdk-android-camera-x.x.x.aar` handles on-device detection and camera preview rendering. It enclose the frame processing logic in a background async task and expose the frame processing handler as an interface to allow customized rendering logic to be implemented. 

If you want to have more control of the camera behavior or use a different source as input (e.g. video source), you can try to integrate with our base SDK which does not have camera module enclosed. You can find the integration guide [here](https://github.com/visenze/videtection-sdk-android-demo/wiki/Integrate-with-Videtection-Base-SDK-(without-camera-support))

# 1 Include dependencies

## 1.1 download library

Download our SDK package file from our dashboard after you register your application successfully. The package file will be like:

`videtection-sdk-android-camera-x.x.x.aar`

## 1.2 config the gradle build file

Put the local library file in `/libs` folder of your project and add below dependency:

```groovy
dependencies {

    // visenze lib dependencies
    implementation 'com.visenze:visearch-android:1.3.8'
    implementation fileTree(dir: 'libs', include: ['*.jar', '*.aar'])
    
    ...
}
```

# 2 Integration

## 2.1 add permission

Add the following permissions into your AndroidManifest.xml file:

```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

## 2.2 initialization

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

|Parameter Name   |Type   |Description   |
|---|---|---|
|applicationContext   |Context   |Android application Context object   |
|token   |String   |auth token get after your application registration successful   |
|callback   |InitWithTokenCallback   |A callback function to indicate if this initial success or not, function(code, message) {}   |


List of code

|Code   |Message   |Code No.   |
|---|---|---|
|SUCCESS   |Successfully initialize the SDK   |0   |
|ACTIVATE_LICENSE_CONNECT_TO_AUTH_SERVER_FAIL   |Not authorized, failed to activate the SDK   |100   |
|ACTIVATE_LICENSE_CONNECT_TO_AUTH_SERVER_NOT_AUTH   |Failed to connect to auth server   |101   |
|ACTIVATE_LICENSE_DEVICE_INVALID   |Invalid policy, failed to activate the SDK   |102   |
|ACTIVATE_LICENSE_DEVICE_EXPIRED   |License expires, failed to activate the SDK   |103   |
|ACTIVATE_LICENSE_DEVICE_VERSION_NOT_SUPPORT   |Android SDK version is not supported, failed to activate the SDK   |104   |
|LOAD_MODEL_ERROR   |Failed to load model   |900   |


## 2.3 define the UI element

In the activity layout xml file, where you are going to implement the camera with detection feature, place this UI element:

```xml
<com.visenze.videtection.camera.CameraSourcePreview
   android:id="@+id/detection_camera_preview"
   android:layout_width="match_parent"
   android:layout_height="match_parent">

</com.visenze.videtection.camera.CameraSourcePreview>
```

Then in the activity class, you can reference to this element as:

```java
private CameraSourcePreview preview = findViewById(R.id.detection_camera_preview);
```

## 2.4 implement the preview frame processor

`CameraSourcePreview` requires a customized frame processor to handle the detection result rendering. You should create a `CustomizedFrameProcessor` extend from `ViFrameProcessor` to customize the UI behaviour:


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
|graphicOverlay   |GraphicOverlay    |A view which renders a series of custom graphics to be overlaid on top of an associated preview. The creator can add graphics objects, update the objects, and remove them, triggering the appropriate drawing and invalidation within the view.   |

Then assign the `CustomizedFrameProcessor` object to the `CameraSourcePreview`:

```java
preview.setFrameProcessor(customizedFrameProcessor);
```

# 3 Supporting Configurations

## 3.1 handle camera preview state and detection state

The following method provide the control of the camera and should be managed in your application's flow and the activity's lifecycle

```java
// start the camera preview, set startProcessing to true to attach a frame processor to process the preview image data
CameraSourcePreview::start(boolean startProcessing)

// stop camera preview.
CameraSourcePreview::stop()

// release camera, should be called in activity onPause method
CameraSourcePreview::release()

// take picture pictureCallback is the compressed image byte data in JPEG format
CameraSourcePreview::getCameraSource::takePicture(Camera.PictureCallback pictureCallback)

// update flash status
CameraSourcePreview::getCameraSource::updateFlashMode(Camera.Parameters.FLASH_MODE_OFF);

//start or stop detection on the frames
CameraSourcePreview::getCameraSource::startProcessing()
CameraSourcePreview::getCameraSource::stopProcessing()

// get camera rotation
CameraSourcePreview::getCameraSource::getRotation()
```

## 3.2 config ignored categories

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

## 3.3 enable motion sensor to auto rotate the detected frame

The visual-based detection and search quality is effected by the orientation of the image. Therefore it is important that we get the correct orientation of the device when processing the frames. It it recommended that the developers can handle both portrait and landscape mode of the camera in your application. However, if your application is constrained in one orientation, you can also turn on the motion sensor orientation detection provided in the SDK. You can simply do this when you place the camera UI element in the layout xml:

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

After turning on the motion sensor, the detected frames will be automatically rotated to align with the detected orientation of the device regardless of the application is in portrait or landscape mode.
