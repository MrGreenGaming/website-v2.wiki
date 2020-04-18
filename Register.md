# Account/Register
[Source](https://github.com/MrGreenGaming/website-v2/blob/master/api/account/account.js#L68-L240https://github.com/MrGreenGaming/website-v2/blob/master/api/account/account.js#L68-L240)
----
  Register new member. Returns user info.

* **URL**
  <br>/api/account/register

* **Method:**
  POST
  
* **Data Params**
  * **username**: User name
  * **password**: User password
  * **email**: User email
  * **ip**: User IP
  * **serial**: MTA Serial (optional)
  * **appId**: API app ID
  * **appSecret**: API app secret

* **Request Body Example**
```JSON
{
    "appId": APPID,
    "appSecret": APPSECRET,
    "password": "Password123$",
    "username": "User_Name",
    "email": "newmail@idontexist.com",
    "ip": "12.345.6.789",
    "serial": "123A0EBD1A07CDAFB9F12D0B4C6D1234"
}
```
***
* **Parameter requirements:**
  * **Password:**
    * Min length: 8
    * Max length: 150
    * Must contain at least 1 lower case letter
    * Must contain at least 1 UPPER case letter
    * Must contain at least 1 number or non-alphanumeric character
  * **Username:**
    * Min length: 3
    * Max length: 150
    * Must NOT contain whitespace
    * Can only contain alphanumeric characters AND underscore _
***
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
***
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

***
  * **Possible Error Returns:**
```JSON
[
   {
      "error":2,
      "errorMessage":"Invalid Password"
   },
   {
      "error":3,
      "errorMessage":"Password must contain lower case letter"
   },
   {
      "error":4,
      "errorMessage":"Password must contain upper case letter"
   },
   {
      "error":5,
      "errorMessage":"Password must contain number or special character"
   },
   {
      "error":6,
      "errorMessage":"Invalid Username"
   },
   {
      "error":7,
      "errorMessage":"Username can not contain whitespaces"
   },
   {
      "error":8,
      "errorMessage":"Username can only contain numbers, letter and _"
   },
   {
      "error":9,
      "errorMessage":"Email is not valid"
   },
   {
      "error":10,
      "errorMessage":"IP address is not valid"
   },
   {
      "error":11,
      "errorMessage":"The username provided is already in use"
   },
   {
      "error":12,
      "errorMessage":"The email address provided is already in use"
   },
   {
      "error":13,
      "errorMessage":"`Something went wrong. Error: ${err.response.data.errorCode || 'N/A'} - ${err.response.data.errorMessage || 'N/A'}`"
   },
   {
      "error":14,
      "errorMessage":"`Something went wrong while registering new member.`"
   },
   {
      "error":15,
      "errorMessage":"`User ${createMemberRes.data.id} registered successfully, but could not fetch details.`"
   },
   {
      "error":16,
      "errorMessage":"`User ${createMemberRes.data.id} registered successfully, but could not fetch details.`"
   }
]
```
