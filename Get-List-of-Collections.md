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
            "id": 410286098,
            "title": "燒烤大將卡式爐 串燒烤肉一爐兩用 「居酒屋級」炙燒輕鬆做",
            "handle": "iwatani-9-15",
            "published_at": "2017-08-24T12:14:46+08:00",
            "template_suffix": "flash",
            "products_count": 8,
            "cover_image_src": "https://cdn.shopify.com/s/files/1/0254/0393/collections/600-3_8e2357f7-efef-4bb3-994e-137cdc9e5903.jpg?v=1504835696",
            "metafields": [
                {
                    "namespace": "citiesocial",
                    "key": "brand-country",
                    "value": "日本"
                },
                {
                    "namespace": "citiesocial",
                    "key": "brand-name",
                    "value": "IWATANI"
                },
                {
                    "namespace": "citiesocial",
                    "key": "discount-off",
                    "value": "37"
                },
                {
                    "namespace": "citiesocial",
                    "key": "ending-datetime-utc",
                    "value": "2017-09-15 15:59"
                },
                {
                    "namespace": "citiesocial",
                    "key": "is-multiple-discount",
                    "value": "true"
                },
                {
                    "namespace": "citiesocial",
                    "key": "normalized-title",
                    "value": "日本 IWATANI 燒烤大將卡式爐 串燒烤肉一爐兩用 「居酒屋級」炙燒輕鬆做 63 折起 | 9/15 結束"
                }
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