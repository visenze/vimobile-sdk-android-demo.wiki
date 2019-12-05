This is a demo application that demonstrates the on-device object detection and on-cloud image search by integrating visenze's vimobile SDK and visearch SDK. If you are interested to try out this demo, please contact our visenze's support to require the access to our SDKs.

If you already have the access to our SDKs, you can follow the steps to setup the demo and try it!

# 1 Download and config vimobile SDK

Request the download url. Then you can download the `vimobile-detection-camera-x.x.x.aar` lib and place it to the `/libs` directory (you can create the libs directory if it does not exist). Please clean and rebuild the project if there's an update of aar SDK.

# 2 Config the vimobile SDK project demo token

Get your `SHA1 Certificate fingerprints` on your dev machine (the follow command) and share it with us, we will generate a demo activation token for you:

```
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

Place the demo activation token in `main/res/values/strings.xml`:

```xml
<string name="vimobile_token">YOUR_ACTIVATION_TOKEN</string>

```

# 3 Config the visearch SDK access keys 

To enable the product search function, you need to provide a setup a visearch application on our dashboard, you can find the getting-started guide [here](https://developers.visenze.com/setup/#Set-up-your-application). Get your the app_key and place it in `main/res/values/strings.xml`:

```xml
<string name="app_key">YOUR_VISEARCH_APP_KEY</string>
```

# 4 Build and Run 

It is all set. You can build the app and test it out on your own devices.