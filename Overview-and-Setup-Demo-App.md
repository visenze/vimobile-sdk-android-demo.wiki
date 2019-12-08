This is a demo application that integrates with ViSenze's ViMobile SDK and ViSearch SDK, in order to demonstrate on-device object detection and in-cloud image search.

If you are interested to try out this demo, please contact ViSenze support to gain access to our SDKs. Once you have access to our SDKs, you can follow these steps to set up and try out the demo!

# 1 Download and config ViMobile SDK

Request the download URL. Then you can download the `vimobile-detection-camera-x.x.x.aar` library and place it in the `/libs` directory (creating the directory if it does not exist). Please clean and rebuild the project if there's an update to our SDK.

# 2 Config the ViMobile SDK project demo token

Find out your `SHA1 Certificate fingerprints` on your dev machine with the following command:

```
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

Share the token with us, and we will generate a demo activation token for you. Place the demo activation token in `main/res/values/strings.xml`:

```xml
<string name="vimobile_token">YOUR_ACTIVATION_TOKEN</string>

```

# 3 Config the ViSearch SDK access keys 

To enable the product search function, you need to have set up a ViSearch application in our dashboard, the [getting-started guide for which can be found here](https://developers.visenze.com/setup/#Set-up-your-application). Copy the `app_key` and place it in `main/res/values/strings.xml`:

```xml
<string name="app_key">YOUR_VISEARCH_APP_KEY</string>
```

# 4 Build and Run 

You're all set. You can proceed to build the app and test it out on your own devices.