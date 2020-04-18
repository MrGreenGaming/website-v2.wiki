# Users/Submit Transaction
[Source](https://github.com/MrGreenGaming/website-v2/blob/master/api/account/users.js#L165-L216)
----
  Submit transaction to user's GreenCoins balance. Validates if user has sufficient funds.

* **URL**
  <br>/api/users/**userId**/coins/submitTransaction

* **Method:**
  POST

* **URL Params**
  * **userId**: User ID

* **Data Params**
  * **amount**: Positive or negative integer
  * **comments**: Description of transaction. Keep this formatted, for example: 'serverName: transactionReason'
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

* **Response:**
  * **Transaction Success:** 200 <br />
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
  * **Transaction Denied (insufficient funds):** 200 <br />
    **Content:** 
```json
{
    "userId": 10262,
    "generated": "2020-04-18T00:34:07.167Z",
    "error": 11,
    "errorMessage": "Transaction denied",
    "coinsBalance": 0
}
```

  * **Returned object:**
    * **userId**: User member ID
    * **generated**: Date of transaction
    * **coinsTransactionId**: Transaction ID
    * **coinsGiven**: Amount of coins given (If amount is a positive integer)
    * **coinsTaken**: Amount of coins taken (If amount is a negative integer)
    * **coinsBalance**: Greencoins balance after transaction




