**Get Collection Details**
----
  Returns data of _****a single collection****_ in JSON format.

* **URL**

  /collections/{{ collection-id }}/

* **Method:**

  `GET`
  
* **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 如下方 Sample Successful Response 所示
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `invalid value: ...`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `Unauthorized access`

* **Sample Successful Response:**  

```json
{
    "collection": {
        "id": 413556946,
        "title": "車用抬頭顯示器 降低車禍機會 開車導航無須低頭",
        "handle": "hudway-10-17",
        "published_at": "2017-09-28T17:54:33+08:00",
        "template_suffix": "flash",
        "products_count": 1,
        "cover_image_src": "https://cdn.shopify.com/s/files/1/0254/0393/collections/collection_fc49b0d6-f796-4e80-8b88-9f510f145ae8.jpg?v=1507599914",
        "metafields": [
            {
                "namespace": "citiesocial",
                "value": "Hudway",
                "key": "brand-name"
            },
            {
                "namespace": "citiesocial",
                "value": "15",
                "key": "discount-off"
            },
            {
                "namespace": "citiesocial",
                "value": "2017-10-17 15:59",
                "key": "ending-datetime-utc"
            },
            {
                "namespace": "citiesocial",
                "value": "true",
                "key": "is_available_oversea"
            },
            {
                "namespace": "citiesocial",
                "value": "Hudway 車用抬頭顯示器 降低車禍機會 開車導航無須低頭 85 折 | 10/17 結束",
                "key": "normalized-title"
            }
        ],
        "slide_images": [
            "https://cdn.shopify.com/s/files/1/0872/8600/products/1_4eba401b-e05e-409e-a295-6dfa34e6e5df.jpg?v=1506592478",
            "https://cdn.shopify.com/s/files/1/0872/8600/products/4_ae3a964f-cb0c-4db6-8cd6-05328e8638de.jpg?v=1506592481",
            "https://cdn.shopify.com/s/files/1/0872/8600/products/ROAD_green-2.jpg?v=1506592485",
            "https://cdn.shopify.com/s/files/1/0872/8600/products/2_bc50941e-20ae-4e35-ba92-56051c4f3d37.jpg?v=1506592487",
            "https://cdn.shopify.com/s/files/1/0872/8600/products/5_489d42fa-7892-4303-b53a-0df521913167.jpg?v=1506592490",
            "https://cdn.shopify.com/s/files/1/0872/8600/products/in_china.jpg?v=1506592493",
            "https://cdn.shopify.com/s/files/1/0872/8600/products/6_13881a00-e18e-49de-8254-87767be2fda4.jpg?v=1506592495"
        ],
        "description_html": "<div>\n <br/>\n 每年有約120,000人因為開車時分心而喪失性命，HUDWAY相信，一定有簡單的方法可以改善這個狀況！為了提升車輛駕駛的安全性，HUDWAY研發了全新的HUDWAY Glass，讓駕駛們無須分心看導航裝置或低頭看手機，完全不用從路面移開視線，就能夠跟隨導航的指引。\n</div>"
    }
}
```