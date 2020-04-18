# Account/Login
[Source](https://github.com/MrGreenGaming/website-v2/blob/master/api/account/account.js#L242-L302)
----
  User login. Returns user info.

* **URL**
  <br>/api/account/login

* **Method:**
  POST
  
* **Data Params**
  * **user**: User email or username
  * **password**: User password
  * **appId**: API app ID
  * **appSecret**: API app secret

* **Request Body Example**
```JSON
{
    "user": EMAIL/USERNAME,
    "password": PASSWORD,
    "appId": APPID,
    "appSecret": APPSECRET
}
```

* **Success Response:**
  * **Code:** 200 <br />
    **Content:** 
```JSON
{
    "userId": 10262,
    "user": "AfuSensi",
    "name": "AfuSensi",
    "profile": {
        "photo": "https://mrgreengaming.com/forums/uploads/profile/photo-10262.jpg",
        "photoThumb": "https://mrgreengaming.com/forums/uploads/profile/photo-thumb-10262.jpg"
    },
    "coinsBalance": 67875,
    "joinDate": "2012-07-11T12:03:31.000Z",
    "joinTimestamp": 1342008211,
    "vip": 1581567352,
    "banned": false
}
```
  * **Returned object:**
    * **userId**: User member ID
    * **user**: Username
    * **name**: Username
    * **profile**:
      * **photo**: URL of forums photo
      * **photoThumb**: URL of forums photo thumbnail
    * **coinsBalance**: Greencoins balance
    * **joinDate**: User forums join date
    * **joinTimestamp**: UNIX timestamp of joinDate
    * **vip**: UNIX timestamp of VIP expiry date, or false if user is not VIP
    * **banned**: true if user is banned on the forums, false otherwise

* **Sample Call:**

