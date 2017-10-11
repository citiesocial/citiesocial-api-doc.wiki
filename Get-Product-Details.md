**Get Product Details**
----
  Returns data of _****a single product****_ in JSON format.

* **URL**

  /products/{{ product-id }}/

* **Method:**

  `GET`
  
* **URL Params**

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

單一規格商品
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
多規格商品
```json
{
    "product": {
        "id": 10699168914,
        "title": "色票保溫隨行杯",
        "handle": "product-9159",
        "tags": "__cp_5865, __cs_is_available_oversea, __mc_393, __proposed_21523, hk, PD_cpd_12787",
        "brand": "PantoneUniverse",
        "published_at": "2017-10-02T09:45:57+08:00",
        "compare_at_price": 1290,
        "price": 1032,
        "cover_image_url": "https://cdn.shopify.com/s/files/1/0254/0393/products/Pantone_41.jpg?v=1506307469",
        "total_inventory_quantity": 427,
        "variants": [
            {
                "title": "黃",
                "inventory_quantity": 40,
                "id": 44831571218,
                "option2": null,
                "option3": null,
                "option1": "黃"
            },
            {
                "title": "紅",
                "inventory_quantity": 78,
                "id": 44831571346,
                "option2": null,
                "option3": null,
                "option1": "紅"
            },
            {
                "title": "粉",
                "inventory_quantity": 40,
                "id": 44831571474,
                "option2": null,
                "option3": null,
                "option1": "粉"
            },
            {
                "title": "紫",
                "inventory_quantity": 39,
                "id": 44831571538,
                "option2": null,
                "option3": null,
                "option1": "紫"
            },
            {
                "title": "藍",
                "inventory_quantity": 76,
                "id": 44831571666,
                "option2": null,
                "option3": null,
                "option1": "藍"
            },
            {
                "title": "綠",
                "inventory_quantity": 38,
                "id": 44831571794,
                "option2": null,
                "option3": null,
                "option1": "綠"
            },
            {
                "title": "灰",
                "inventory_quantity": 76,
                "id": 44831571922,
                "option2": null,
                "option3": null,
                "option1": "灰"
            },
            {
                "title": "黑",
                "inventory_quantity": 40,
                "id": 44831571986,
                "option2": null,
                "option3": null,
                "option1": "黑"
            }
        ]
    }
}
```