# Account/Details Multiple
[Source](https://github.com/MrGreenGaming/website-v2/blob/master/api/account/account.js#L353-L413)
----
  Get multiple user details in one POST

* **URL**
  <br>/api/account/details-multiple

* **Method:**
  POST
  
* **Data Params**
  * **users**: Array of user ID's
  * **appId**: API app ID
  * **appSecret**: API app secret

* **Request Body Example**
```JSON
{
    "users": [
        {
            "userId": 10262
        },
        {
            "userId": 1
        }
    ],
    "appId": APPID,
    "appSecret": APPSECRET
}
```
* **Success Response:**
  * **Code:** 200 <br />
    **Content:** 
```JSON
{
    "users": [
        {
            "users": 10262,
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
        },
        {
            "users": 1,
            "name": "Ywa",
            "joinDate": "2008-11-05T14:28:05.000Z",
            "joinTimestamp": 1225895285,
            "coinsBalance": 48155,
            "profile": {
                "photo": "https://mrgreengaming.com/forums/uploads/profile/photo-1.png",
                "photoThumb": "https://mrgreengaming.com/forums/uploads/profile/photo-1.png"
            },
            "vip": false,
            "banned": false
        }
    ]
}
```
  * **Returned object:**
    * **(Array) users:**
 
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

