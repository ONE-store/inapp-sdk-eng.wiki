# Getting Started

## Download SDK 

You can download Library/ Source Code / Test APK, which are provided by ONE store

> * [Download](./IAP-Download)

You can find the guide on the website, and such guide file is not distributed separately.
The sample code is shared at GitHub, and such code is not distributed separately.


> * [Sample Code](https://github.com/ONE-store/inapp-sdk)
> * Clone URL : https://github.com/ONE-store/inapp-sdk.git

Sample codes are divided into the branches of the GitHub*. The branch details are as follows;
> * [master](https://github.com/ONE-store/inapp-sdk/tree/master) : Basic description
> * [iap_sample_dev](https://github.com/ONE-store/inapp-sdk/tree/iap_sample_dev) : Application project implemented with IAP
> * [unity_adaptor](https://github.com/ONE-store/inapp-sdk/tree/unity_adaptor) : Library project for the implementation of IAP in the Unity environment
> * [unity_sample](https://github.com/ONE-store/inapp-sdk/tree/unity_sample) : Unity Application project implemented with unity_adaptor


*GitHub is the name of the program (website) that provides the guide. 


The IAP library can be occasionally updated for the purpose of changing service policies, adding features or bug patch. Once the IAP library is updated, the relevant notice is posted on ONE store developer center and the emails are sent to the developer who has been registered at ONE store developer center.

App developers are required to apply the latest IAP SDK, which is registered at the developer center. If the previous version SDK is applied, it may make it impossible to normally purchase products, and the registration of an App may be rejected by the developer center.


## Upload In-App Product

The application ID(AID) and product ID of an In-App is necessary to use the IAP. That means you are required to register in advance the Apps and In-App products that you will publish in the developer center. The types of In-App products are as below.

> You don’t have to upload APK file while registering an In-App.

ONE store IAP requires you to decide the In-App type in advance. The API 'consume' related to product consumption does not exist in the IAP. 

|Type of In-App|Description|Remarks|
|-----|-----|-----|
|Consumable |Repurchase/Repeat purchase is allowed at any time|Even if not consumed, this type of product can be repurchased and purchased repeatedly.|
|Non-consumable|Once purchased, this type of In-App  cannot be repurchased||
|Subscription|Once purchased, this type of In-App  cannot be repurchased for a certain period of time|You can check the remaining period through query in the SDK|
|Monthly Auto Renewable Subscription|A certain amount of money is automatically paid every month for up to one year |You can cancel the auto renewal through query in the SDK|

> The use of Trial Version In-App is not recommended.

### How to Register

In-App registration takes two forms – Bulk registration & individual registration

#### How to Register In-App Products in Bulk
 
 This feature allows you to easily edit and upload in bulk In-App product lists (CSV) that you downloaded from Google Play Developer Console, Naver Appstore Developer Center, etc.
 
> 1. Download In-App product lists from other developer consoles in the csv format. 
> 1. Download ONE store developer center’s upload form or click this [link.](http://dev.onestore.co.kr/devpoc/reference/attach/inapp-excel-sample-kr.xlsx/TstoreDevCenter/FAQ_googlePlay2ONEstore) **(Refer to ① in the picture)**
> 1. Copy/Paste the csv files that you downloaded from other developer centers in the ONE store developer center’s upload form.
> 1. Upload the completed file (xls) on ONE store developer center. **(Refer to ② in the picture)**
> 1. Check the uploaded In-App, AID and product ID.

![enter image description here]
(https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_inapp_products_csv.png "Registering In-app products by uploading csv file.png")



#### How to Register In-App Products Individually

Log in to ONE store developer center, go to [Apps] menu, and register an In-App by clicking [Register App].

![enter image description here]
(https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_app.png "Registering Application.png")

- - - 

Register an In-App product at **[In-App]**
> Before registering an In-App product, you are required to register payment and financial information, including bank account information
> 
![enter image description here]
(https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_inapp_product.png "Registering In-app product.png")
- - - 

Click [Register In-App] to enter In-App information.

* Enter In-App product title in [In-App Title] and select the type of the In-App.
* The In-App path is used later for review by ONE store developer center. Type in the path where the corresponding product is located.
* Enter the product price including VAT in [Basic Price] of In-App.
* When all inputs are complete, click [Save] button.

![enter image description here]
(https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_inapp_information.png "Detailed information for In-app product.png")

- - - 
Check the registered In-App item, "AID" and "product ID".

![enter image description here]
(https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_product_id.png "How to find the AID and PID.png")


## Download ONE store & service App 

ONE store IAP vesion 4 works normally when the latest versions of ONE store App and ONE store service are installed on the user’s mobile device.

Once ONE store app is executed, ONE store service is automatically downloaded.

If the ONE store app is not installed on the Android device for development, you can download the app at: http://m.onestore.co.kr/mobilepoc/etc/downloadGuide.omp

<br>

# In-App Purchase Model

You need to consider model before using IAP SDK. Here, the model means a whole flow taking into account the items below: 

 - Purchase (payment) through the IAP SDK
 - Authentication for purchase (payment) 
 - How to get permissions within an App 

## Built-in Model

The built-in model is used to immediately deliver an In-App product through an App alone installed on the Smartphone without connecting to the App server.

This model unlocks the In-App embedded in and purchased through the App once the payment is completed.

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/img_builtin_model.png "Built-in Model.png")

**Flow**
> 1.  An App calls the IAP API to request a payment
1. IAP Plug-in sends a payment request to IAP server, and the IAP server processes the request and delivers the payment result.
1. The IAP Plug-in passes the payment result to the App.
1. The purchased In-App product is approved to be used
<br>**[caution]**
 >> Flows of 3-1 and 3-2 are strongly recommended where the App approves the In-App to be used after receiving the payment result and verifying **TxID (Transaction Identifier) e-Receipt**.

## Server Model

The server model allows an App to connect to the App server after the payment for an In-App purchase is completed. The model is used either to request and receive permission for the use of the In-App product or to download the corresponding product. 

ONE store provides **TID Purchase History API** and **TxID e-Receipt Verification API** for you to identify the permission in the App server in real-time by checking the purchase history in the IAP server in real-time. 

![enter image description here](https://github.com/ONE-store/inapp-sdk/wiki/images/img_server_model.png  "Server Model.png")

**Flow**
> 1. An App calls the IAP API to request a payment.
> 1. IAP Plug-in sends a payment request to IAP server, and the IAP server processes the request and delivers the payment result.
> 1. The IAP Plug-in passes the payment result to the App.
> 1. The App sends a request to the App server to confirm permission to use the purchased In-App
> 1. The App server confirms the permission. 
> 1. The use of the In-App item is approved according to the confirmation made by the App server.
<br>**[caution]**
  >> Flow of 5.1 is strongly recommended where the App server approves the use of the In-App product after sending a request to the IAP server to re-confirm the purchase. 

<br>

# Implement In-App Purchase (with IAP SDK)

The IAP SDK is a development tool to support ONE store payment feature for an App.  
Library is provided in two types as seen below (currently, providing ‘. aar’ is under consideration).


> * Android Library (.aar)
> * Java Library (.jar)

The IAP SDK is provided in .jar for Android and structured as follows:

```
iap_plugin folder
    L iap_plugin_[version].aar
    L iap_plugin_[version].jar
```

> For more detail, refer to  [Reference](./IAP-Reference-SDK) and [Sample Code](https://github.com/ONE-store/inapp-sdk/tree/iap_sample)

<br>

## Set up Library
Locate the library included in the IAP SDK in a proper position as seen below: 

> ex: [Project folder]/app/libs/

Set up Build Script(ex: app/build.gradle) file to include the library. 

 - Java Library (.jar)
```{gradle}
dependencies {
    compile files('libs/iap_plugin_[version]_[build date].jar')
}
```
 - Android Library (.aar)
```{gradle}
allprojects {
    repositories {
        flatDir {
            dirs 'libs'
        }
    }
}

dependencies {
    compile(name:'iap_plugin_[version]_[build date]', ext:'aar')
}
