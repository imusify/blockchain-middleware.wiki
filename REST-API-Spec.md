### Error Handling

When an error occurs, all API requests return a 4xx status code and the following error payload:

    {
      errorCode: int,       # error-code
      errorMessage: string  # description of the problem
    }



---



### API Authentication

All requests must send a valid **access token** in the HTTP header `Authorization` with this format: `Bearer {access-token}`. An example header would look like this:

    Authorization: Bearer 0271b072-80bc-4231-9a73-1f11472fa7fd
If the API request does not include a valid access token, the REST api returns `403 Forbidden`.



---



### API: send {amout} to {address} 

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



### API: balance {address}


Get the current $IMU balance of an address

**Request**

    GET /imu/balance/{address}
**Response**

Success: `200 OK`

    {
      balance: int
    }



---



### API: create wallet {passphrase}


Send `amount` of $IMU tokens to the specified address.

**Request**

    POST /wallet/create
    {
      password: string
    }
**Response**

Success: `200 OK`

    {
      address: string,
      privateKey: string
    }
