#### Table of Contents

* [Error Handling](#error-handling)
* [API Authentication](#api-authentication)
* [API: send {amount} $IMU to {address}](#api-send-amount-imu-to-address)
* [API: Get $IMU balance of an address](#api-get-imu-balance-of-an-address)
* [API: create wallet {passphrase}](https://github.com/imusify/blockchain-middleware/wiki/REST-API-Spec/_edit#api-create-wallet-passphrase)

---

## Error Handling

When an error occurs, all API requests return a 4xx status code and the following error payload:

    {
      errorCode: int,       # error-code
      errorMessage: string  # description of the problem
    }



---

## API Authentication

All requests must send a valid **access token** in the HTTP header `Authorization` with this format: `Bearer {access-token}`. An example header would look like this:

    Authorization: Bearer 0271b072-80bc-4231-9a73-1f11472fa7fd
If the API request does not include a valid access token, the REST api returns `403 Forbidden`.

---


## API: send {amount} $IMU to {address} 

Send `amount` of $IMU tokens to the specified address.

**Request**

    POST /imu/send
    {
      amount: int,
      address: string
    }
**Response**

Success: `200 OK`



---



## API: Get $IMU balance of an address


Get the current $IMU balance of an address

**Request**

    GET /imu/balance/{address}

**Response**

Success: `200 OK`

    {
      address: string
      balance: int
    }



---



## API: create wallet {passphrase}


Send `amount` of $IMU tokens to the specified address.

**Request**

    POST /wallets/create
    {
      password: string  # minimum 10 characters
    }

**Response**

Success: `200 OK`

    {
      address: string,
      privateKey: string
    }
