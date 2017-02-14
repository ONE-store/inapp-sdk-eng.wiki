# Server API 
ONE store provides two types of the server API to allow you to check if the user has legitimately purchased the items.


**TID Purchase History API**

This API intends to check the In-App purchase history of the user by using the TID issued at the time of purchase request by the developer.

**e-Receipt Verification API**

This API allows you to verity if TxID and receipt is issued in the IAP server via the verification server and to identify if the purchase history exists by using the TxID and receipt issued at the time of purchase completion by ONE store. 
(This feature is provided in the SDK, however a serer-to-server call is recommended if there is a separate developer server.)


<br>

## TID Purchase History API

This API checks the purchase history by using as a key the TID, which is generated at the time of purchase request (sendPaymentRequest) and sent by the developer.

###API Conntection Flow

![alt text](https://github.com/ONE-store/inapp-sdk/wiki/images/img_tid_api_flow.png)


> **Notice** 
> 
* It is recommended to use the e-receipt verification API if the App server is not run.
* The developer is required to manage the TID value as a unique value.
* In case the purchase requests are made using a duplicate TID, the TID is assigned to the latest purchase request and it is not available to check the previous purchase history.

<br>

### TID Purchase History Inquiry Request

**Request URI**

|Type|URI|
|-----|-----|
|For ‘Commercialize’|http://iap.tstore.co.kr:8090/billIntf/billinglog/billloginquiry.action|
|For ‘Develop’|http://iapdev.tstore.co.kr:8082/billIntf/billinglog/billloginquiry.action|


**Reference**

|Parameter|Limit |sample|Description|	
|-----|-----|-----|-----|
|DATE|8|20161130|This is the product purchase date |
|APPID|10|OA00012345|This is the Application ID|
|TIDCNT|2|20|This indicates the number of TIDs used for checking payment information. Up to 20 inquiries can be checked|
|TID|100|'TIDCNT=2&TID=12313|12324'|This is the payment ID issued by the developer|

> TUp to 20 TIDs can be requested according to the number of 'TIDCNT', and the TIDs are differentiated using **‘ | ’**.

**Sample**

- **Example: request to IAP Server for development**

```http
http://iapdev.tstore.co.kr:8082/billIntf/billinglog/billloginquiry.action?DATE=20160715&APPID=OA00027256&TIDCNT=2&TID=12313|12324
```

- **Example: request to IAP Server for commercial use**

```http
http://iap.tstore.co.kr:8090/billIntf/billinglog/billloginquiry.action?DATE=20160715&APPID=OA00027256&TIDCNT=2&TID=12313|12324
```