# Account/Details
[Source](https://github.com/MrGreenGaming/website-v2/blob/master/api/account/account.js#L304-L351)
----
  Get user account info

* **URL**
  <br>/api/account/details

* **Method:**
  POST
  
* **Data Params**
  * **userId**: User ID
  * **appId**: API app ID
  * **appSecret**: API app secret

* **Request Body Example**
```JSON
{
  "userId": USERID,
  "appId": APPID,
  "appSecret": APPSECRET
  
}
```

* **Success Response:**
  * **Code:** 200 <br />
    **Content:** 
```
{
    "userId": 10262,
    "name": "AfuSensi",
    "joinDate": "2012-07-11T12:03:31.000Z",
    "joinTimestamp": 1342008211,
    "coinsBalance": 67875,
    "profile": {
        "photo": "https://mrgreengaming.com/forums/uploads/profile/photo-10262.jpg",
        "photoThumb": "https://mrgreengaming.com/forums/uploads/profile/photo-thumb-10262.jpg"
    },
    "vip": 1581567352,
    "banned": false
}
```
  * **Returned object:**
    * **userId**: User member ID
    * **name**: Username
    * **joinDate**: User forums join date
    * **joinTimestamp**: UNIX timestamp of joinDate
    * **coinsBalance**: Greencoins balance
    * **profile**:
      * **photo**: URL of forums photo
      * **photoThumb**: URL of forums photo thumbnail
    * **vip**: UNIX timestamp of VIP expiry date, or false if user is not VIP
    * **banned**: true if user is banned on the forums, false otherwise

* **Sample Call:**

