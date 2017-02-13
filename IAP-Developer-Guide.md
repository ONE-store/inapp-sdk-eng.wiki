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
> 1. Download ONE store developer center’s upload form or click this link. [Refer to ① in the picture](http://dev.onestore.co.kr/devpoc/reference/attach/inapp-excel-sample-kr.xlsx/TstoreDevCenter/FAQ_googlePlay2ONEstore) **(그림 내 ①)**
> 1. Copy/Paste the csv files that you downloaded from other developer centers in the ONE store developer center’s upload form.
> 1. Upload the completed file (xls) on ONE store developer center (Refer to ② in the picture). **(그림 내 ②)**
> 1. Check the uploaded In-App, AID and product ID.

![enter image description here]
(https://github.com/ONE-store/inapp-sdk/wiki/images/inapp_dev_guide_regist_inapp_products_csv.png "Registering In-app products by uploading csv file.png")
