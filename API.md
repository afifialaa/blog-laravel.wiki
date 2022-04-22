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






# Article

## Routes

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /blog/article  |create a new article  |
| DELETE           | /blog/article/{id}  |delete an article|
| PUT           | /blog/article/{id}  |update an article|
| GET           | /blog/article/{id}  |read an article|
| GET           | /blog/articles  |read all articles|
| GET           | /blog/articles/{page}  |paginate all article|

## **Article Create**
* **URL**

    /blog/article

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. title: string
    2. content: string
    3. description: string

* **example** :

    `{'email':'johndoe@email.com', 'password':'doe123'}`
    
*  **Success Response**
    * **code** 200
    * **content** `{"msg": "Article was created"}'`
    
    
## **Article Delete**
* **URL**

    /blog/article/{id}

* **Method**

    DELETE

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. id: string

* **example** :

    `{'id': '2'}`
    
*  **Success Response**
    * **code** 200
    * **content** `{"msg": "Article was deleted"}'`

## **Article Update**
* **URL**

    /blog/article/{id}

* **Method**

    PUT

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. id: string

* **example** :

    `{'title': 'some title', content: 'content of the article', 'description': 'new description'}`
    
*  **Success Response**
    * **code** 200
    * **content** `{"msg": "Article was updated"}'`

## **Article Read**
* **URL**

    /blog/article/{id}

* **Method**

    GET

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. id: string

* **example** :

    `/blog/article/3`
    
*  **Success Response**
    * **code** 200
    * **content** `{
    "article": {
        "id": 3,
        "content": "content of the article",
        "description": "description of the article",
        "user_id": 20,
        "created_at": "2022-04-13T18:01:52.000000Z",
        "updated_at": "2022-04-22T21:05:31.000000Z",
        "view_count": 2,
        "title": "title of the article"
    }
}'`

## **Article Index**
* **URL**

    /blog/articles

* **Method**

    GET

* **Headers**

    `Content-Type: application/json`

* **Request Params**


* **example** :

    `/blog/articles`
    
*  **Success Response**
    * **code** 200
    * **content** `{'articles': {
        "current_page": 1,
        "data": [
            {
                "id": 1,
                "content": "content of article 1",
                "description": "description of article 1",
                "user_id": 19,
                "created_at": "2022-04-11T20:20:32.000000Z",
                "updated_at": "2022-04-11T20:20:32.000000Z",
                "view_count": 0,
                "title": "title of article 1"
            },
            {
                "id": 2,,
                "content": "content of article 2",
                "description": "description of article 2",
                "user_id": 19,
                "created_at": "2022-04-11T20:21:52.000000Z",
                "updated_at": "2022-04-11T20:21:52.000000Z",
                "view_count": 0,
                "title": "title of article 2"
            }
    }}'`


## **Article Paginate**
* **URL**

    /blog/articles/{page}

* **Method**

    GET

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. page: string

* **example** :

    
*  **Success Response**
    * **code** 200
    * **content** `{'articles': {
        "current_page": 2,
        "data": [
            {
                "id": 1,
                "content": "content of article 1",
                "description": "description of article 1",
                "user_id": 19,
                "created_at": "2022-04-11T20:20:32.000000Z",
                "updated_at": "2022-04-11T20:20:32.000000Z",
                "view_count": 0,
                "title": "title of article 1"
            },
            {
                "id": 2,,
                "content": "content of article 2",
                "description": "description of article 2",
                "user_id": 19,
                "created_at": "2022-04-11T20:21:52.000000Z",
                "updated_at": "2022-04-11T20:21:52.000000Z",
                "view_count": 0,
                "title": "title of article 2"
            }
    }}'`