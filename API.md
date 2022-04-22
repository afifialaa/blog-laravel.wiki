# Authentication

## Routes

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /user/register  |create a new user  |
| POST           | /user/login  |authenticate  a user|

## **User Register**
* **URL**

    /user/register

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. name: string
    2. email: string
    3. password: string

* **example** :

    `{'name': 'john doe', 'email':'johndoe@email.com', 'password':'doe123'}`
    
*  **Success Response**
    * **code** 201
    * **content** `{"token": "91c183b139a5d6b044366916399fc4fd6da2e3fed32575dfa83a8091997eeabc"}'`

## **User Login**
* **URL**

    /user/login

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. email: string
    2. password: string

* **example** :

    `{'email':'johndoe@email.com', 'password':'doe123'}`
    
*  **Success Response**
    * **code** 200
    * **content** `{"token": "91c183b139a5d6b044366916399fc4fd6da2e3fed32575dfa83a8091997eeabc"}'`