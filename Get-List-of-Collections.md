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
            ...
            "metafields": [
                {
                    "namespace": "a",
                    "key": "b",
                    "value": "c"
                },
                ...
            ]
        }
        ...
    ]
}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `invalid value: ...`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `Unauthorized access`

* **Sample Successful Response:**

response parameters:  

"id": 閃購 id  
"title": 閃購名稱  
"handle": 僅citiesocial內部使用  
"published_at": 僅citiesocial內部使用  
"template_suffix": 僅citiesocial內部使用  
"products_count": 該檔閃購 商品總數  
"cover_image_src": 閃購 cover image  
"primary_group_id": 僅citiesocial內部使用  
"metafields": 紀錄閃購 data 用，只要看裡面的key跟value即可  
(  
 "key": "brand-country" --> 品牌國家  
 "key": "brand-name"  --> 品牌名稱  
 "key": "discount-off" --> discount off maximum percentage (ex: 40 --> 最高六折)  
 "key": "ending-datetime-utc" --> 結束時間(timezone: UTC)  
 "key": "is-multiple-discount" --> 僅citiesocial內部使用  
 "key": "normalized-title" --> 閃購名稱（加上metafields的資訊後的完整版)  
)  



```json
{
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
        },
        {
            "id": 411099474,
            "title": "無線高傳真實木音響 簡約設計.溫潤質感 超越小音響的聲音水準",
            "handle": "celia-and-perah-9-15",
            "published_at": "2017-08-28T18:56:51+08:00",
            "template_suffix": "flash",
            "products_count": 5,
            "cover_image_src": "https://cdn.shopify.com/s/files/1/0254/0393/collections/CELIA_PERAH_600_20170908_73180c04-f982-4212-ba59-30e25042172d.gif?v=1504835268",
            "metafields": [
                {
                    "namespace": "citiesocial",
                    "key": "brand-name",
                    "value": "CELIA&PERAH"
                },
                {
                    "namespace": "citiesocial",
                    "key": "discount-off",
                    "value": "12"
                },
                {
                    "namespace": "citiesocial",
                    "key": "ending-datetime-utc",
                    "value": "2017-09-15 15:59"
                },
                {
                    "namespace": "citiesocial",
                    "key": "normalized-title",
                    "value": "CELIA&PERAH 無線高傳真實木音響 簡約設計.溫潤質感 超越小音響的聲音水準 88 折 | 9/15 結束"
                }
            ],
            "primary_group_id": 16
        },
        {
            "id": 411978130,
            "title": "迷你冰淇淋機 一個按鈕即能輕鬆做出美味可口的個性化冰品",
            "handle": "recolte-9-15",
            "published_at": "2017-09-04T18:44:17+08:00",
            "template_suffix": "flash",
            "products_count": 4,
            "cover_image_src": "https://cdn.shopify.com/s/files/1/0254/0393/collections/30_7b57872c-9f38-4b4a-8125-f5da60763658.jpg?v=1504835235",
            "metafields": [
                {
                    "namespace": "citiesocial",
                    "key": "brand-country",
                    "value": "日本"
                },
                {
                    "namespace": "citiesocial",
                    "key": "brand-name",
                    "value": "recolte"
                },
                {
                    "namespace": "citiesocial",
                    "key": "discount-off",
                    "value": "62"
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
                    "value": "日本 recolte 迷你冰淇淋機 一個按鈕即能輕鬆做出美味可口的個性化冰品 38 折起 | 9/15 結束"
                }
            ],
            "primary_group_id": 15,
            "video_url": "https://www.youtube.com/embed/KaUXdvYTI3k?ecver=2"
        }
    ]
}
```