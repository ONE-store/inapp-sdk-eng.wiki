

# What is ONE store In-App Purchase? 

ONE store In-App Purchase (hereafter referred to as “IAP”) is an authentification and billing system that allows ONE store users to separately purchase in-app products within an app. If IAP module is applied to developer’s app, ONE store service app identifies the corresponding app and performs the payment process at the time when access to in-app products and payment is requested. ONE store app also allows you to manage the in-app products and check the payment details. 

ONE IAP service structure is as follows:

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/onestore_inapp_structure.png "ONE store In-app Structure.png")

The IAP module is provided as Java development library, which is called IAP SDK (In-App Purchase Software Development Kit). If the SDK is applied to the developer’s app and functions related to IAP are called, requests are passed to the IAP server. The IAP server generates response data in the JSON format and sends it to the developer’s app. 



# Recommended Development Environment

The following development environment is required to apply the IAP SDK to application for Android.


* Android version 2.3 and above(API version 9 and above)
* [Java SDK version 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Android studio version 2.0 and above](https://developer.android.com/studio/index.html)

>* The following development environment is recommended for Eclipse.
	<br> - [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads)
	<br> - [ADT Plug-in for Eclipse version 15 and above](http://developer.android.com/sdk/eclipse-adt.html)



# IAP Setting App

The IAP Library does not work normally on the device not registered to Korean Carrier. However, if “IAP Setting App” is installed, it is available to use IAP Library for development. So you can do test related to IAP on your apps before distribution. This app is used to create a fake device information needed for using API. You can download this app in the following link.

![IAP Setting App’s Icon & Main Screen](http://tstore.rbipt.com/dev3.0/img/temp/ex-github20170622.png)

After installing and launching “IAP Setting App”, You can see the screen like the [Figure]. 
To use a fake device information on the In-app Purchase,

1. Mark the checkbox, “Enable Setting”.
2. Select “Carrier” and then input “MDN”.
3. Click the “Save” Button.
4. Make sure that a result of “Foreign dev mode” in “Setup State” is “true”. 
5. Exit from this app and then Test your Apps.

* [MDN Setting App | APK](http://dev.onestore.co.kr/devpoc/reference/attach/iap_mdn_setting.apk/TstoreDevCenter/Tools_IAP)