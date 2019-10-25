# API Documentation

[Example Documentation](Example)

Table of contents:
* [Get all associates](#get-all-associates)
* [Create new associate](#create-new-associate)
* [Login](#login)
* [Get associate by ID](#get-associate-by-id)

## Get all associates

  Returns json data for all associates.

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


## Login

  Attempt to log in with a username and password.

### URL

  /login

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

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`
