**Get List of Collections**
----
  Returns list of _****ongoing flash-sale collections****_ in JSON format.

* **URL**

  /collections/flash-all/

* **Method:**

  `GET`
  
*  **URL Params**

   **Optional:**
 
   `count=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
    "collections": [
        {
            "id": 123,
            "title": "日本餐具組",
            "handle": "iwatani-9-15",
            "published_at": "2017-08-24T12:14:46+08:00",
            "template_suffix": "flash",
            "products_count": 8,
            "cover_image_src": "https://cdn.shopify.com/abc.png",
            "metafields": [
                {
                    "namespace": "citiesocial",
                    "key": "brand-country",
                    "value": "日本"
                },
                ...
            ],
            "primary_group_id": 15
        }
        ...
    ]
}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```