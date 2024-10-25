# Python Backend Endpoints
##  /backend/GetPrices
Method: GET 

Endpoint to get prices from the backend.
Logs the process of retrieving prices and handles any request exceptions.
Returns:
  Response: JSON response containing the prices or an error message.
##  /backend/buyActive
Method: POST

Logs:
  - Logs the request for asset purchase.
  - Logs errors and warnings for missing parameters, user not found, asset not found, and insufficient funds.
  - Logs successful asset purchase and updates to the user's balance.
Request JSON:
```json
  {
    "userId": int,
    "assetName": str,
    "amount": int
  }
```
Responses:
  - 200: Asset successfully purchased.
```json
    {
      "message": "Актив успешно куплен",
      "new_balance_usd": float
    }
```
  - 400: Missing required parameters or insufficient funds.
```json
    {
      "error": "userId, asset и amount обязательны" | "No money"
    }
```
  - 404: User or asset not found.
```json
    {
      "error": "Пользователь не найден" | "Актив не найден"
    }
```
  - 500: Internal server error.
```json
    {
      "error": str
    }
```
Exceptions:
  - Catches and logs any exceptions that occur during the asset purchase process.
##  /backend/sellActive
Method: POST
Logs the request for selling an asset and processes the sale if the user and asset details are valid.
Request JSON:
```json
  {
    "userId": int,
    "assetName": str,
    "amount": int
  }
```
Returns:
  JSON response with a success message and the new balance in USD if the sale is successful.
  JSON response with an error message if there are any issues with the request or the sale process.
Possible Errors:
  - Missing userId, assetName, or amount in the request JSON.
  - User not found in the database.
  - Insufficient quantity of the asset to sell.
  - Asset not found in the user's portfolio.
  - Any other exceptions during the process.
Logs:
  - Info logs for request initiation, successful sale, and updated balance.
  - Warning logs for missing user, insufficient asset quantity, and asset not found.
  - Error logs for missing required fields and any exceptions.
# Python Database Endpoints
## - /db/login
Method: POST

Request JSON:
```json
  {
    "email": "user@example.com",
    "password": "userpassword"
  }
```
Responses:
  200 OK:
```json
    {
      "message": "Вход выполнен успешно!",
      "user": {
        "id": <user_id>,
        "username": <username>,
        "email": <email>
    }
```
  400 Bad Request:
```json
    {
      "error": "Пожалуйста, заполните все поля."
    }
```
  400 Bad Request:
```json
    {
      "error": "Пользователь с таким адресом электронной почты не найден.",
      "status": "error"
    }
```
  400 Bad Request:
```json
    {
      "error": "Неверный пароль.",
      "status": "error"
    }
```
Logs:
  - Вход пользователя с адресом {email}
  - Пользователь не ввел адрес электронной почты или пароль.
  - Поиск пользователя с адресом {email}
  - Пользователь с адресом {email} не найден.
  - Неверный пароль для пользователя с адресом {email}.
  - Пользователь {email} успешно вошел в систему.
##  /db/register
# Python Assets Endpoint
##  /assets/getPrices
##  /assets/getUser
##  /assets/addUser
##  /assets/addStock
# Python Admin Endpoints
##  /admin/getUsersPnL
##  /admin/getAssetsDistribution
##  /admin/getAssetsDistribution
##  /admin/getUserAssets
##  /admin/updateUserAssets
