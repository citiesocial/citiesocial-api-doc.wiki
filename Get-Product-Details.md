**Get List of Collections**
----
  Returns list of _****ongoing flash-sale collections****_ in JSON format.

* **URL**

  /products/{product_id}/

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{
    "product": {
        "id": 9809129938,
        "title": "壽喜燒圓鍋",
        "handle": "product-7953",
        "tags": "__cp_5231, __cp_5718, __mc_778, __proposed_17732",
        "brand": "IWATANI",
        "published_at": "2017-06-29T09:47:49+08:00",
        "compare_at_price": 1500,
        "price": 1190,
        "cover_image_url": "https://cdn.shopify.com/s/files/1/0254/0393/products/iwatani_001-20.jpg?v=1502706964",
        "total_inventory_quantity": 70,
        "variants": [
            {
                "title": "Default Title",
                "inventory_quantity": 70,
                "id": 36698431250,
                "option2": null,
                "option3": null,
                "option1": "Default Title"
            }
        ]
    }
}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `invalid value: ...`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `Unauthorized access`

* **Sample Successful Response:**

```json
{
    "product": {
        "id": 9809129938,
        "title": "壽喜燒圓鍋",
        "handle": "product-7953",
        "tags": "__cp_5231, __cp_5718, __mc_778, __proposed_17732",
        "brand": "IWATANI",
        "published_at": "2017-06-29T09:47:49+08:00",
        "compare_at_price": 1500,
        "price": 1190,
        "cover_image_url": "https://cdn.shopify.com/s/files/1/0254/0393/products/iwatani_001-20.jpg?v=1502706964",
        "total_inventory_quantity": 70,
        "variants": [
            {
                "title": "Default Title",
                "inventory_quantity": 70,
                "id": 36698431250,
                "option2": null,
                "option3": null,
                "option1": "Default Title"
            }
        ]
    }
}
```