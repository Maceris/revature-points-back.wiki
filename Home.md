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
| `/associates?trainerId=`        | `GET`                  |
| `/associates/login`        | `POST`                 |
| `/associates/:id`          | `GET`, `PUT`, `DELETE` |
| `/trainers`                | `GET`, `POST`          |
| `/trainers/login`          | `POST`                 |
| `/trainers/:id`            | `GET`, `PUT`           |
| `/purchases`               | `GET`, `POST`          |
| `/purchases?associateId=`         | `GET`                  |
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
    **Content:** `[{ associateId : 12, fname: "Michael",  lname: "Bay", username: "explosionboy", password: "password123", balance: 1200, trainerId: 1 }, { associateId : 13, fname: "Steve",  lname: "Harvey", username: "gameshowjoe", password: "Password1", balance: 73, trainerId: 1 }]`
 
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
 
   `{ associateId : 0, fname: [string],  lname: [string], username: [string], password: [string], balance: [integer], trainerId: 2 }`
   

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ associateId : 12, fname: "Michael",  lname: "Bay", username: "explosionboy", password: "password123", balance: 0, trainerId: 0 }`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Get associates for trainer

  Returns JSON data about all the associates in a trainers batch.

### URL

  /associates?trainerId=

### Method:

  `GET`
  
### Query Params

   **Required:**
 
   `id=[integer]`

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ associateId : 12, fname: "Michael",  lname: "Bay", username: "explosionboy", password: "password123", balance: 1200, trainerId: 7 }, { associateId : 13, fname: "Steve",  lname: "Harvey", username: "gameshowjoe", password: "Password1", balance: 73, trainerId: 7 }]`
 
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
    **Content:** `{ associateId : 12, fname: "Michael",  lname: "Bay", username: "explosionboy", password: "password123", balance: 1200, trainerId: 1 }`
 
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
    **Content:** `{ associateId : 12, fname: "Michael",  lname: "Bay", username: "explosionboy", password: "password123", balance: 1200, trainerId: 1 }`
 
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
 
   `{ associateId : [integer], fname: [string],  lname: [string], username: [string], password: [string], balance: [integer], trainerId: [integer] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ associateId : 12, fname: "Michael",  lname: "Bay", username: "explosionboy", password: "password123", balance: 1200, trainerId: 1 }`
 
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
    **Content:** `{ associateId : 12, fname: "Sean",  lname: "Pen", username: "freshlydeletedboy", password: "password123", balance: 1200, trainerId: 1 }`
 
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
    **Content:** `[{ trainerId : 1, fname: "Adam",  lname: "AlsoAdam", username: "adam", password: "password2" }, { trainerId : 2, fname: "Bruce",  lname: "Lee", username: "steve33", password: "D6?erR@f^N$ReaYS" }]`
 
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
    **Content:** `{ associateId : 12, fname: "Michael",  lname: "Bay", username: "explosionboy", password: "password123", balance: 1200, trainerId: 1 }`
 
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
 
   `{ trainerId : 0, fname: [string],  lname: [string], username: [string], password: [string] }`
   

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ trainerId : 3, fname: "Mike",  lname: "Smith", username: "msmith", password: "ZPUc+r-7P!Cn5A92" }`
 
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
    **Content:** `{ trainerId : 3, fname: "Mike",  lname: "Smith", username: "msmith", password: "ZPUc+r-7P!Cn5A92" }`
 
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
 
   `{ trainerId : [integer], fname: [string],  lname: [string], username: [string], password: [string] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ trainerId : 3, fname: "Mike",  lname: "Smith", username: "msmith", password: "ZPUc+r-7P!Cn5A92" }`
 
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
    **Content:** `[{ p_id: 1, associateId: 2, p_time: 1571965281485, r_id:1 }, { p_id: 2, associateId: 2, p_time: 1571965281495, r_id:1 }]`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

## Get all purchases made by a specific associate

  Returns JSON data for all purchases made by a specific associate

### URL

  /purchases?associateId=

### Method:

  `GET`
  
### Query Params

   associateId

### Data Params

  None

### Success Response:

  * **Code:** 200 <br />
    **Content:** `[{ p_id: 1, associateId: 2, p_time: 1571965281485, r_id:1 }, { p_id: 2, associateId: 2, p_time: 1571965281495, r_id:1 }]`
 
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
 
   `{ p_id: 0, associateId: [integer], p_time: [integer], r_id:[integer] }`
   

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ p_id: 1, associateId: 2, p_time: 1571965281485, r_id:1 }`
 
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
    **Content:** `{ p_id: 1, associateId: 2, p_time: 1571965281485, r_id:1 }`
 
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
 
   `{ p_id: [integer], associateId: [integer], p_time: [integer], r_id:[integer] }`

### Success Response:

  * **Code:** 200 <br />
    **Content:** `{ p_id: 1, associateId: 2, p_time: 1571965281485, r_id:1 }`
 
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