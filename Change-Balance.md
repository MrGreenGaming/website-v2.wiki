# Users/Change Balance
[Source](https://github.com/MrGreenGaming/website-v2/blob/master/api/account/users.js#L113-L163)
----
  Change user's GreenCoins balance

* **URL**
  <br>/api/users/**userId**/coins/changeBalance

* **Method:**
  POST

* **URL Params**
  * **userId**: User ID

* **Data Params**
  * **amount**: Positive or negative integer
  * **appId**: API app ID
  * **appSecret**: API app secret

* **Request Body Example**
```JSON
{
    "amount": 10,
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
    "generated": "2020-01-24T16:45:33.754Z",
    "coinsTransactionId": 139335,
    "coinsGiven": 10,
    "coinsBalance": 67885
}
```
  * **Returned object:**
    * **userId**: User member ID
    * **generated**: Date of transaction
    * **coinsTransactionId**: Transaction ID
    * **coinsGiven**: Amount of coins given (If amount is a positive integer)
    * **coinsTaken**: Amount of coins taken (If amount is a negative integer)
    * **coinsBalance**: Greencoins balance after transaction

* **Sample Call:**

