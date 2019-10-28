# API Documentation

Table of contents:
* [Route summary](#route-summary)
* [Get all associates](#get-all-associates)
* [Create new associate](#create-new-associate)
* [Get associates for trainer](#get-associates-for-trainer)
* [Associate Login](#associate-login)
* [Get associate by ID](#get-associate-by-id)
* [Update associate by ID](#update-associate-by-id)
* [Delete associate by ID](#delete-associate-by-id)
* [Get all trainers](#get-all-trainers)
* [Trainer Login](#trainer-login)
* [Create new trainer](#create-new-trainer)
* [Get trainer by ID](#get-trainer-by-id)
* [Update trainer by ID](#update-trainer-by-id)
* [Get all purchases](#get-all-purchases)
* [Get all purchases made by a specific associate](#get-all-purchases-made-by-a-specific-associate)
* [Create new purchase](#create-new-purchase)
* [Get purchase by ID](#get-purchase-by-id)
* [Update purchase by ID](#update-purchase-by-id)
* [Get all rewards](#get-all-rewards)
* [Create new reward](#create-new-reward)
* [Get reward by ID](#get-reward-by-id)
* [Update reward by ID](#update-reward-by-id)
* [Delete reward by ID](#delete-reward-by-id)

## Route summary

| Route                      | Methods                |
|----------------------------|------------------------|
| `/associates`              | `GET`, `POST`          |
| `/associates?t_id=`        | `GET`                  |
| `/associates/login`        | `POST`                 |
| `/associates/:id`          | `GET`, `PUT`, `DELETE` |
| `/trainers`                | `GET`, `POST`          |
| `/trainers/login`          | `POST`                 |
| `/trainers/:id`            | `GET`, `PUT`           |
| `/purchases`               | `GET`, `POST`          |
| `/purchases?a_id=`         | `GET`                  |
| `/purchases/:id`           | `GET`, `PUT`           |
| `/rewards`                 | `GET`, `POST`          |
| `/rewards/:id`             | `GET`, `PUT`, `DELETE` |

## Get all associates

  Returns JSON data for all associates.

### URL

  /associates

### Method:

  `GET`
  
### URL Params

   None

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ a_id : 12, f_name: "Michael",  l_name: "Bay", username: "explosionboy", password: "password123", balance: 1200, t_id: 1 }, { a_id : 13, f_name: "Steve",  l_name: "Harvey", username: "gameshowjoe", password: "Password1", balance: 73, t_id: 1 }]`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Create new associate

  Creates a new associate.

### URL

  /associates

### Method:

  `POST`
  
### URL Params

   None

### Data Params

  **Required:**
 
   `{ a_id : 0, f_name: [string],  l_name: [string], username: [string], password: [string], balance: [integer], t_id: 2 }`
   

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ a_id : 12, f_name: "Michael",  l_name: "Bay", username: "explosionboy", password: "password123", balance: 0, t_id: 0 }`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Get associates for trainer

  Returns JSON data about all the associates in a trainers batch.

### URL

  /associates?t_id=

### Method:

  `GET`
  
### Query Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ a_id : 12, f_name: "Michael",  l_name: "Bay", username: "explosionboy", password: "password123", balance: 1200, t_id: 7 }, { a_id : 13, f_name: "Steve",  l_name: "Harvey", username: "gameshowjoe", password: "Password1", balance: 73, t_id: 7 }]`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Trainer doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Associate Login

  Attempt to log in with a username and password.

### URL

  /associates/login

### Method:

  `POST`
  
### URL Params

   None

### Data Params

  **Required:**
 
   `{ username: [string], password: [string] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ a_id : 12, f_name: "Michael",  l_name: "Bay", username: "explosionboy", password: "password123", balance: 1200, t_id: 1 }`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Get associate by ID

  Returns JSON data about a single associate.

### URL

  /associates/:id

### Method:

  `GET`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ a_id : 12, f_name: "Michael",  l_name: "Bay", username: "explosionboy", password: "password123", balance: 1200, t_id: 1 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Associate doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


## Update associate by ID

  Update a single associate.

### URL

  /associates/:id

### Method:

  `PUT`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  **Required:**
 
   `{ a_id : [integer], f_name: [string],  l_name: [string], username: [string], password: [string], balance: [integer], t_id: [integer] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ a_id : 12, f_name: "Michael",  l_name: "Bay", username: "explosionboy", password: "password123", balance: 1200, t_id: 1 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Associate doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Delete associate by ID

  Delete a single associate.

### URL

  /associates/:id

### Method:

  `DELETE`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ a_id : 12, f_name: "Sean",  l_name: "Pen", username: "freshlydeletedboy", password: "password123", balance: 1200, t_id: 1 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Associate doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Get all trainers

  Returns JSON data for all trainers.

### URL

  /trainers

### Method:

  `GET`
  
### URL Params

   None

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ t_id : 1, f_name: "Adam",  l_name: "AlsoAdam", username: "adam", password: "password2" }, { t_id : 2, f_name: "Bruce",  l_name: "Lee", username: "steve33", password: "D6?erR@f^N$ReaYS" }]`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Trainer Login

  Attempt to log in with a username and password.

### URL

  /trainers/login

### Method:

  `POST`
  
### URL Params

   None

### Data Params

  **Required:**
 
   `{ username: [string], password: [string] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ a_id : 12, f_name: "Michael",  l_name: "Bay", username: "explosionboy", password: "password123", balance: 1200, t_id: 1 }`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


## Create new trainer

  Creates a new trainer.

### URL

  /trainers

### Method:

  `POST`
  
### URL Params

   None

### Data Params

  **Required:**
 
   `{ t_id : 0, f_name: [string],  l_name: [string], username: [string], password: [string] }`
   

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ t_id : 3, f_name: "Mike",  l_name: "Smith", username: "msmith", password: "ZPUc+r-7P!Cn5A92" }`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Get trainer by ID

  Returns JSON data about a single trainer.

### URL

  /trainers/:id

### Method:

  `GET`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ t_id : 3, f_name: "Mike",  l_name: "Smith", username: "msmith", password: "ZPUc+r-7P!Cn5A92" }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Trainer doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


## Update trainer by ID

  Update a single trainer.

### URL

  /trainers/:id

### Method:

  `PUT`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  **Required:**
 
   `{ t_id : [integer], f_name: [string],  l_name: [string], username: [string], password: [string] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ t_id : 3, f_name: "Mike",  l_name: "Smith", username: "msmith", password: "ZPUc+r-7P!Cn5A92" }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Trainer doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Get all purchases

  Returns JSON data for all purchases.

### URL

  /purchases

### Method:

  `GET`
  
### URL Params

   None

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ p_id: 1, a_id: 2, p_time: 1571965281485, r_id:1 }, { p_id: 2, a_id: 2, p_time: 1571965281495, r_id:1 }]`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Get all purchases made by a specific associate

  Returns JSON data for all purchases made by a specific associate

### URL

  /purchases?a_id=

### Method:

  `GET`
  
### Query Params

   a_id

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ p_id: 1, a_id: 2, p_time: 1571965281485, r_id:1 }, { p_id: 2, a_id: 2, p_time: 1571965281495, r_id:1 }]`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Create new purchase

  Creates a new purchase.

### URL

  /purchases

### Method:

  `POST`
  
### URL Params

   None

### Data Params

  **Required:**
 
   `{ p_id: 0, a_id: [integer], p_time: [integer], r_id:[integer] }`
   

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ p_id: 1, a_id: 2, p_time: 1571965281485, r_id:1 }`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Get purchase by ID

  Returns JSON data about a single purchase.

### URL

  /purchases/:id

### Method:

  `GET`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ p_id: 1, a_id: 2, p_time: 1571965281485, r_id:1 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Purchase doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


## Update purchase by ID

  Update a single purchase.

### URL

  /purchases/:id

### Method:

  `PUT`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  **Required:**
 
   `{ p_id: [integer], a_id: [integer], p_time: [integer], r_id:[integer] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ p_id: 1, a_id: 2, p_time: 1571965281485, r_id:1 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Purchase doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Get all rewards

  Returns JSON data for all rewards.

### URL

  /rewards

### Method:

  `GET`
  
### URL Params

   None

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ r_id: 1, name: "Backpack", price: 10000, stock: 7 }, { r_id: 2, name: "Fidget Spinner", price: 1000, stock: 30 }]`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


## Create new reward

  Creates a new reward.

### URL

  /rewards

### Method:

  `POST`
  
### URL Params

   None

### Data Params

  **Required:**
 
   `{ r_id: 0, name: [string], price: [integer], stock: [integer] }`
   

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ r_id: 1, name: "Backpack", price: 10000, stock: 7 }`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


## Get reward by ID

  Returns JSON data about a single reward.

### URL

  /rewards/:id

### Method:

  `GET`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ r_id: 1, name: "Backpack", price: 10000, stock: 7 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Reward doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`


## Update reward by ID

  Update a single reward.

### URL

  /rewards/:id

### Method:

  `PUT`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  **Required:**
 
   `{ r_id: [integer], name: [string], price: [integer], stock: [integer] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ r_id: 1, name: "Backpack", price: 10000, stock: 7 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Reward doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`



## Delete reward by ID

  Delete a single reward.

### URL

  /rewards/:id

### Method:

  `DELETE`
  
### URL Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ r_id: 1, name: "Backpack", price: 10000, stock: 7 }`
 
### Error Response:

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Reward doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`