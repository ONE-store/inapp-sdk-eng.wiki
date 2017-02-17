
# App Info

## AID or PID
|Item|Required or Not|Update Available or Not|Limit|Remarks|
|-----|-----|-----|-----|-----|
|AID|Required|Non-modifiable|10|`OA00207200`|
|PID|Required|Non-modifiable|10|`0000207200`|

AID means a unique Android App ID starting with `OA`. It is also called Application ID and App ID. PID, a 10-digit numeric ID replacing OA with `00`, is used as well.

> Ex : if AID is `OA00207200`, PID is `0000207200`. The PID is used to create connection specifications such as  [http://onesto.re/**0000207200**](http://onesto.re/0000207200)


## Title/Description 

|Item|Required or Not|Update Available or Not|Limit|Remarks|
|-----|-----|-----|-----|-----|
|App Title|App Title|Frequently modifiable|50 characters||
|Summary|App Title|**Modifiable after review**|100 characters|It is available to fetch with ONE Click|
|Publisher's Description|App Title|Frequently modifiable|1,300 characters|It is available to fetch with ONE Click|
|Publisher's Description Image|Optional|Frequently modifiable|1024x500, jpg, png||
|Youtube URL|Optional|Frequently modifiable|URL|It is available to use Youtube, tvcast, etc.|

* **App Title** (title, app name, mother app name):
app title displayed on ONE store.

* **Summary** (brief description, app description for search): 
summary description displayed in ONE store search.

* **Publisher's Description** (detailed description): 
detailed description displayed in [App Details] page.

* **Publisher's Description Image** (graphic image):
the image is used as a background image in the app details screen and for promotion.

* **Youtube URL** (promotion video): 
video link for app description

## App Image

|Item|Required or Not|Update Available or Not|Limit|Remarks|
|:-----:|:-----:|:-----:|-----|-----|
|Icon|Required|Frequently modifiable|512X512 PNG, JPG, GIF|It is available to fetch with ONE Click|
|스크린 샷|Required|Frequently modifiable|PNG, JPG  with size less than 1Mb<br>(Up to 8 shots)|It is available to fetch with ONE Click|


* **Icon** (High resolution icons): 
It is recommended to round the corner of app icon and transparently alpha-process the background.

* **ScreenShots**
It is recommended to use 1280x720 or 720x1280 resolution for a preview image. Length and breadth is automatically distinguished depending on the x, y values of the image file.

## Category

### App Type 

|Main Category|Sub Category|Detailed Category Code|
|-----|-----|-----|
|Game|- |Puzzle/Board Game|
||-|Simulation|
||-|Arcade|
||-|RPG|
||-|Action|
||-|Sports|
||-|Others|
||-|Shooting|
|App|FUN|FUN|
||-|SNS|
||-|Fortune/Psychological Test|
||-|Phone Theme/Launcher|
||-|TV/Movie/Pictorial|
||-|Comic|
||-|Photo/Camera|
||-|Music/Audio|
|App|Lifestyle/Location|Information/Audio|
||-|Information/Audio|
||-|Lifestyle|
||-|Productivity|
||-|Travel/Region/Traffic|
||-|Shopping|
||-|Business/Finance|
|App|Language/Education|English|
||-|Chinese/Japanese|
||-|Kids|
||-|Education|
||-|App Book/Audio Book|


### Content Ratings

|Ratings|Remarks|
|:-----:|-----|
|For ALL||
|12+||
|15+||
|18+|This requires the `Age Rating Number of the GRAC` (Game Rating & Administration Committee)|

> - All apps comply with Internet content ratings.
> - All games comply with the GRAC’s content ratings.
> - Each product, including webtoon service (Korea Publication Ethics Commission), complies with the regulations of legal inspection agencies

## SEO Information 

|Item|Required or Not|Required or Not|Limit|Remarks|
|-----|-----|-----|-----|-----|
|Title for Search|Required|**Modifiable after review**|50|For Naver search|
|Tag|Optional|**Modifiable after review**|Up to 10 tags||
|Package Name|Optional|Package Name|Android pkgName|For Naver search|


* **Title for Search**
If an app title is reviewed and distributed as a title exposed in Naver’s integrated search, the title will be reflected in Naver search.

> Titles indicating rankings/publicity, such as ‘First Raking’ app or ‘Popular’, which are irrelevant to the app title, will be rejected during the review. 

* **Tag**
Tag information is used for ONE store search, and up to 10 tags can be uploaded.

> If tags have keywords, such as ‘Kakao Talk’ or ‘Facebook’, which are irrelevant to the app title, the tags will be rejected during the review.

* **Package Name***
If you add the address of the app which has been published on Google Play Store, the same app will be reflected in Naver’s integrated search. 

> Reference: [Search on Naver (blog)](http://blog.tstore.co.kr/184)



## Collected Information & Intellectual Property Right


### Location Information
Enter information by following the instructions below if an app uses location information.

|Item|Consent to Use or Not|Transmit to Server or Not|Remarks|
|:-----:|:-----:|:-----:|-----|
|Location Information|Yes|Transmitted|It requires to upload a Government-Issued Location Information Business Certificate file|
|-|Yes|Not Transmitted|It requires consent not to transmit location information.|
|-|No|-|-|
> If incorrect information is entered, it will be rejected during the review.


### Personal Information
Enter information by following the instructions below if an app collects/uses personal information for signing up. 


|Item|Consent to Use or Not|Remarks|
|:-----:|:-----:|-----|
|Personal Information|Yes|It requires to enter Privacy Policy URL|
|-|No||

> If incorrect information is entered, it will be rejected during the review.

### Intellectual Property Right
 Enter if an app uses the third party’s intellectual property rights (IP).
 
 
|Item|Consent to Use or Not|Remarks|
|:-----:|:-----:|-----|
|Intellectual Property Right|Yes|It requires to upload the Written Permission from the IP Owner|
|-|No||

> If you violate the third party’s intellectual property rights (IP), you will be subject to sanctions, including prohibition of sale, through the IP center.

## Customer Support Contact Information

|Item|Required or Not|Update Available or Not|Limit|Remarks|
|-----|-----|-----|-----|-----|
|Company Name|Required|Frequently modifiable|50characters|Developer’s name which is exposed in ONE store and Naver search.|
|E-mail|Required|Frequently modifiable|Email|E-mail address for customer services|
|Phone Number|Optional|Frequently modifiable |phone|Phone number for customer services|
|Website|Optional|Frequently modifiable|URL|Company’s website address|


* **Company Name**
Company name is exposed in the app details page and in Naver search as the developer name of the app, and can be used as follows:

**Example**

|App|Company Name|Publisher Name|Remarks|
|:-----:|:-----:|:-----:|:-----:|
|HIT|Nexon Korea|Nexon Korea|Publisher – game studio|
|Syrup Wallet|Syrup Wallet|Syrup Wallet|Company name – brand name|


**우선 순위**
 
|구분|상세|예시|
|-----|-----|------|
|1번|상품 정보의 판매사명|시럽 월렛|
|2번|개발사 정보의 상호명|SK플래닛|
|3번|개발사 정보의 담당자명|홍길동| 

# 가격 및 배포정보

* **기본가격**
유료 상품의 가격정보 입니다. 최대 10만원까지 등록 가능합니다. 

* **판매채널**
 * 맵핑된 ONE 스토어의 마켓 정보 입니다. 
 * 맵핑을 진행한 경우, 각 스토어의 `구 상품 ID`가 노출됩니다. 
 * 맵핑을 하지 않은 경우, ONE 스토어의 AID가 노출됩니다.

# APK 정보 

APK를 업로드 자동으로 Androidmenifest.xml에 등록되는 정보가 노출됩니다. 

|구분|설명|샘플|비고|
|-----|-----|-----|-----|
|번호|AID에 포함된 APK 파일의 인덱스|`2`|멀티 APK 등록 및 단말별 배포 가능|
|파일명|APK 파일의 이름|`KakaoTalk-5.7.2(239).apk`||
|날짜|파일 업로드 날짜|`2016.07.26 14:49:04 (UTC+09:00)`||
|Version Code/Name|Androidmenifest.xml의 정보|`239` / `5.7.2` ||
|ARM|ARM 사용여부|`미사용`||
|지원 단말|지원단말 정보를 클릭해서 선택할 수 있음| `55개 단말 지원 / 360개 단말 미지원`||
|OS Version|Androidmenifest.xml의 minSDK를 기준으로 지원하는 OS정보를 표시|`Min 2.3 ~ Max 7.0`||
|Permission|사용하는 퍼미션 정보 |`42개 권한 제공`||

## 지원 단말 설정시 케이스 

|구분|내용|비고|
|지원|현재 지원하고 있는 단말의 목록입니다.||
|시스템 제외|`Androidmenifest.xml` 정보를 기반으로 제외된 단말 목록|OS 미지원 등|
|개발자 제외|개발자가 직접 제외한 단말 목록|직접 단말을 제외하거나, APK를 여러개 등록한 경우| 

> 하나의 단말은 무조건 하나의 APK와 맵핑됩니다. 따라서 다른 APK에서 지원하는 단말은 **개발자 제외** 단말로 표시됨

## APK 등록 오류 케이스 

|파일 등록 실패 Case|안내문구|
|-----|-----|
|확장자가 apk가 아닐 경우| *.apk 파일만 등록이 가능합니다.|
|등록된 파일 용량이 350MB 이상 일 경우|350MB 이하 파일만 등록 가능합니다.|
|등록된 파일 내 바이러스 혹은 악성코드 발견 시|등록하신 파일 내 바이러스 또는 악성코드가 발견되었습니다. |
|ARM Plug-in 적용 시 최신 버전이 아닐 경우|ARM Plug-In 최신 버전을 적용해 주시기 바랍니다.|
|minSdkversion 미설정 시 |minSdkversion이 설정되어 있지 않습니다.|
|Version Name 미설정 시  |Version Name이 설정되어 있지 않습니다. |
|Package Name 미설정 시  |Package Name이 설정되어 있지 않습니다. |
|Package Name 중복 시   |동일한 Package name을 다른 상품에서 사용하고 있습니다. Package name을 변경해주세요.|
|Singing 미설정 시   |Signing 설정을 해주시기 바랍니다.|
|Private Key 사용 여부   |Signing에 필요한 Private Key를 설정해 주시기 바랍니다.|
|유효기간 미설정 시(혹은 기준 이하일 경우)    |유효기간을 25년 이상(권장)으로 설정해 주시기 바랍니다.|
|T money Permission 이 존재하는 경우    |"Androidmanifest.xml에서 “com.tmoney.vending.INBILLING” 퍼미션을 삭제하시기 바랍니다.|
|인앱 version이 3 이 아닌 경우|Androidmanifest.xml에서 “iap:api_version”의 값을 3이상 으로 설정해주시기 바랍니다.<br />`<meta-data android:name=”iap:api_version” android:value=”3” />`|
|APK 파일명 길이가 100자를 초과하는 경우|파일명이 너무 깁니다. 확장자를 포함하여 100자 이하로 파일명을 변경하신 후 다시 등록해주세요.|
|기존 APK 파일의 Signing Key가 다른 경우|기존 APK 파일과 Singing Key 가 일치하지 않습니다.|
|Plug-in 방식 ARM 적용시|‘Plug-in’ 방식의 ARM 지원이 종료되어 apk 파일 등록이 불가능 합니다 ‘시스템 자동 적용’ 방식으로 ARM 적용 후 다시 등록해주시기 바랍니다.|

|구분|내용|비고|
|-----|-----|-----|
|T머니 커스텀 퍼미션 사용|인앱 구버전에 적용된 커스텀 퍼미션 삭제 필요 |`<uses-permission android:name=“com.tmoney.vending.INBILLING”/>`<br />`<permission android:name=“com.tmoney.vending.INBILLING”/>`|
|iap:api_version이 2 이상 사용|구버전 인앱 SDK 업로드 차단 |허용 3 이상|

> iap:api_version이 4 이상 사용하면 Wifi 전용 단말 등에서 결제가 가능하며, 3이하 버전을 사용할 경우에는 자동으로 wifi 단말에는 맵핑되지 않습니다.


# 배포 및 판매 상태 정보  

## 검증요청 버튼을 활성화 시키는 방법

배포는 검증이 필요한 경우와 필요하지 않은 경우로 나뉘며, 검증이 필요한 경우에는 반드시 검증요청 버튼을 활성화 시켜서 요청을 해야한다. 
버튼이 활성화 되는 케이스는 아래와 같으므로, 필요한 경우 참고하도록 한다. 
 
|케이스|구분|비고|
|-----|-----|-----|
|1. |신규 APK 등록 / 업데이트시||
|2. |인앱 상품 등록 후 셀프테스트 완료시||
|3. |수집정보 위치기반 서비스 사업 신고필증(파일) 수정시||
|4. |수집정보 위치정보 변경시 (아니오 -> 예)||
|5. |수집정보 개인정보 변경시 (아니오 -> 예)||
|6. |지적재산권 이용권한 증빙서류 수정시||
|7. |지적재산권 정보 변경시 (아니오 -> 예)||
|8. |상품유형 이용등급 수정시|- 게임외 -> 게임 변경시<br />- 게임 이용등급 변경시<br />- 게임외 유형에서 이용등급을 낮은 등급으로 변경시
|9. |검색용 상품 제목 변경시|


## AID 상품의 판매 상태 구분 

|판매상태 |내용|변경가능|비고|
|-----|-----|-----|-----|
|등록중|상품을 등록해서 검증요청하지 않은 상태|등록중 > 판매대기|
|판매대기|검증 완료된 상품을 상용에 배포하지 않은 상태 |판매대기 > 판매중||
|판매중|상품을 배포한 상태|판매중 > 판매중지||
|판매중지|개발자가 상품의 배포를 중지한 상태|판매중지 > 판매중|구매내역이 있으면 재 다운로드 가능(판매중지-다운허용)|
|판매금지|운영자가 상품을 배포를 중지한 상태|상태변경 불가|재다운로드 차단됨|

### 인앱 상품의 판매 상태

|상태  |정의  |수정 가능  |삭제 가능 |비고|
|-----|-----|-----|-----|-----|
|등록중 |인앱 상품 등록 후 검증을 받지 않은 상태| O |  O |selftest 가능 및 인앱 상품 정보 수정 가능|
|판매대기|최초 부모상품 / 인앱 상품을 등록 후 검증이 완료된 상태|제목만 수정가능 |X |부모상품에서 개발자가 ‘판매개시’ 버튼 클릭 시, 부모상품과 인앱 상품이 ‘판매중’으로 변경|
|판매중 |해당 인앱 상품이 정상적으로 판매되고 있는 상태  |제목만 수정가능 |X |판매중인 부모상품에 새로운 인앱 상품 등록 시, 검증이 완료되면 ‘판매중’으로 변경|
|판매중지|개발자에 의해 임의로 판매가 중지된 상태  |X  | X  |결제불가 상태|
|판매불가|운영자에 의해 판매가 금지된 상태 | X |  X |결제불가 상태|

### 부모 상품에 따른 인앱 상품의 상태

|부모상품 상태변경|IAP 판매대기 상품 상태변경 | IAP 판매중 상품 상태변경 | IAP 판매중지 상품 상태변경 | IAP 판매불가 상품 상태변경|
|-----|-----|-----|-----|-----|
|**판매중 > 판매중지**| 판매대기 > 판매대기 | 판매중 > 판매중 |  판매중지 > 판매중지 | 판매불가 > 판매불가|
|**판매중지 > 판매중**| 판매대기 > 판매대기 | 판매중 > 판매중 |  판매중지 > 판매중지 | 판매불가 > 판매불가|
|**판매중 > 판매불가** | 판매대기 > 판매불가 | 판매중 > 판매불가 | 판매중지 > 판매불가 |판매불가 > 판매불가|
|**판매중지 > 판매불가**|  판매대기 > 판매불가 | 판매중 > 판매불가 | 판매중지 > 판매불가 |판매불가 > 판매불가|
|**판매불가 > 판매중지** |이전 상태로 복구 |이전 상태로 복구 |이전 상태로 복구 | 이전 상태로 복구 |


## 판매 상태에 따른 상품 관리 메뉴 on/off

|상태| 케이스 |**예약정보**|판매정보|가격 및 배포정보|신규APK|인앱정보|**상용APK**|**검증정보**|
|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|등록중|검증요청 이전|X|O|O|O|O|X|X|
|-|검증완료 또는 반려 이후|X|O|O|O|O|X|O|
|판매대기|판매 예약정보 설정 시|O|O|O|O|O|X|O|
|판매중|기본 상태|X|O|O|O|O|O|O|
|-|판매 예약정보 설정 시|O|O|O|O|O|O|O|
|판매중지|기본 상태|X|O|O|O|O|O|O|
|-|판매 예약정보 설정 시|O|O|O|O|O|O|O|
|판매불가|X|O|O|O|O|O|O|

# 구글/네이버 상품정보 ONE클릭 가져오기 시, 자동으로 가져오는 정보 

|1depth|2depth|M/O|type|File Format|비고|타 스토어 상품정보 Import 시|
|-----|-----|-----|-----|-----|-----|-----|
|기본정보|제목|M|Input Box | - |최대 50자|각 필드별 최대 허용 문자까지만 가져옴|
||한줄 설명|M|Input Box| - |최대 100자|각 필드별 최대 허용 문자까지만 가져옴|
||상품설명|M|Text Box| - |최대 1,300자|각 필드별 최대 허용 문자까지만 가져옴|
||상품설명 이미지|M|File upload|JPG, PNG|해상도 : 1024 x 500 px<br />* 타 마켓의 그래픽 이미지와 동일한 사이즈/포맷|해당사항 없음|
||Youtube|O|Input Box| URL|||해당사항 없음|
|상품 이미지|대표 아이콘|M|File upload|JPG, PNG, GIF|해상도 : 512 x 512 px|최대 해상도 초과 시 이미지 자동리사이징|
||스크린 샷|M|File upload|JPG, PNG, GIF|최소 2개 이상, 최대 8개 등록 필수<br />해상도 : 1300 x 1300 px 이하 용량 1MB 이하|최대 해상도 초과 시 이미지 자동리사이징<br />기타 포맷일 경우 JPG로 포맷변환|
|카테고리|Step01. 상품유형|M|Select Box| - | - |해당사항 없음|
||Step02. 이용등급|M|Select Box| - | - |해당사항 없음|
|검색 및 연결정보||검색용 상품제목|M|Input Box| - | - |해당사항 없음|
||Tag (개발자)|O|Input Box| tag text|최대 10개|해당사항 없음|
||패키지네임|O|Input Box|text|Google Play 패키지 네임|구글에서 불러올 경우 자동으로 채움|
|수집정보 및 지적재산권|위치정보|M|Radio Button|- | - |해당사항 없음|
||개인정보|M|Radio Button <br />Input Box| - | - |해당사항 없음|
||지적재산권|M|Radio Button| - | - |해당사항 없음|
|판매자 정보|판매자명|M|Input Box|text|자유롭게 작성가능 (개발자 회원정보에 해당 내용이 있을 경우 호출하여 노출됨)|해당사항 없음|
||E-mail|M|Input Box|text| - | 해당사항 없음|
||전화번호|O|Input Box|text| - | 해당사항 없음|
||웹사이트|O|Input Box|url| - | 해당사항 없음|       


## 회원 탈퇴시 상품 상태 변경 

|상품상태|변경사항|비고|
|-----|-----|-----|
|등록중 / 판매대기|상품 내 판매예약 정보가 있는 경우 | 판매 예약 취소 및 상품(AID) 삭제|
|-|검증 중인 상품이 있는 경우 | 검증완료 후 상품(AID) 삭제|
|-|등록/연동된 인앱 상품이 있는 경우 | 인앱 상품 삭제 및 연동 정보 삭제|
|-|등록/연동된 ARM 적용 apk가 있는 경우 | 연동 정보 삭제|
|판매중|판매불가 – 다운불가 상태로 변경||
|판매중지|판매불가 – 다운불가 상태로 변경||
|판매금지|현 상태 유지||