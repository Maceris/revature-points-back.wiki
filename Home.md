# API Documentation

[Example Documentation](Example)

Table of contents:
* [Get all associates](#get-all-associates)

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
    **Content:** `[{ id : 12, firstname: "Michael",  lastname: "Bay", username: "explosionboy", password: "password123", balance: 12003 }, { id : 13, firstname: "Steve",  lastname: "Harvey", username: "gameshowjoe", password: "Password1", balance: 73 }]`
 
### Error Response:

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

### Sample Call:

  ```javascript
    $.ajax({
      url: "/associates",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
