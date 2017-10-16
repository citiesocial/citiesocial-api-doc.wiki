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
"slide_images": 閃購輪播圖 長方形 cover images
"description_html": 閃購文案html


```json
{
    "collections": [
        {
            "id": 413556946,
            "title": "車用抬頭顯示器 降低車禍機會 開車導航無須低頭",
            "handle": "hudway-10-17",
            "published_at": "2017-09-28T17:54:33+08:00",
            "template_suffix": "flash",
            "cover_image_src": "https://cdn.shopify.com/s/files/1/0254/0393/collections/collection_fc49b0d6-f796-4e80-8b88-9f510f145ae8.jpg?v=1507599914",
            "primary_group_id": 18,
            "video_url": "https://youtu.be/c8C6k1c6xAA",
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
        },
        {
            "id": 413624466,
            "title": "超聲波清洗機「1分鐘」徹底清潔灰塵/污垢 專業清洗簡單擁有",
            "handle": "smartclean-10-19",
            "published_at": "2017-09-29T17:52:35+08:00",
            "template_suffix": "flash",
            "cover_image_src": "https://cdn.shopify.com/s/files/1/0254/0393/collections/800_9fbfb5bb-3f12-491e-9888-d796cad55aef.jpg?v=1507772732",
            "primary_group_id": 18,
            "video_url": "https://youtu.be/NnXYYDUDzHk",
            "slide_images": [
                "https://cdn.shopify.com/s/files/1/0872/8600/products/E8_BC_AA_E6_92_AD_E5_9C_963_1220x715_ea8a81fb-6dc3-4006-9927-294540f58b5e.jpg?v=1506678761",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/E8_BC_AA_E6_92_AD_E5_9C_962_1220x715_3a807aa2-79e1-465f-a00d-bfa7c8757397.jpg?v=1506678767",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/E8_BC_AA_E6_92_AD_E5_9C_961_1220x715_00d0b261-d01f-4520-aa27-307f7185a8b5.jpg?v=1506678764",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/1220x715_bac3736c-b928-423f-9e9d-1c8f15adcefd.jpg?v=1506678770",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/1220x715_TQMSM7p.jpg?v=1506678773"
            ],
            "description_html": "<div>\n <br/>\n 我們專注於設計和製造價格合理的產品，同時一直在推廣獨特的設計，優質的專利產品。我們樂於與您分享創新的超聲波技術，讓您時刻擁有潔淨，安全，優質和時尚的享受。專注生產眼鏡，珠寶等超聲波清洗機，致力為每一個家庭提供全方位，專業，優質，安全，高科技的超聲波清洗機。透過創新的超聲波技術，定必令您的視野更加清晰並且使您的珠寶保持如新的閃耀。\n</div>"
        },
        {
            "id": 413209170,
            "title": "新一代扣環掛勾 多功能的隨身助「手」",
            "handle": "lulabop-10-13",
            "published_at": "2017-09-22T11:18:22+08:00",
            "template_suffix": "flash",
            "cover_image_src": "https://cdn.shopify.com/s/files/1/0254/0393/collections/COLLECTION_4358e1d0-4ecd-4d65-933f-55bf5e9f87d7.jpg?v=1507254343",
            "primary_group_id": 18,
            "video_url": "https://youtu.be/IRLSm0CKV4g",
            "slide_images": [
                "https://cdn.shopify.com/s/files/1/0872/8600/products/GarageTireSkates4_b9c784e7-e295-4831-9703-cef0f25c955b.png?v=1506050308",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/HotelSuitcase4_ce93ff7d-ea5e-4c78-9b14-e20d977cade6.png?v=1506050312",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/GirlsBar_6765099b-b743-448a-94ac-86694ec81157.png?v=1506050320",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/GirlsBarBathroom2_52ed9dc3-8c40-4127-9211-e5220a778e0e.png?v=1506050323",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/VespaHelmet2_1_a3b6a870-e43e-48a1-a9cd-006c72418e76.png?v=1506050327",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/ShoppingCart4_694a67ab-e17e-486c-80b0-99abff5f8f79.png?v=1506050331",
                "https://cdn.shopify.com/s/files/1/0872/8600/products/TrainSuitcase3_715ef5bc-3572-4cd3-9084-094d6a83f294.jpg?v=1506050335"
            ],
            "description_html": "<div>\n <br/>\n 於2012年創立的美國品牌Lulabop，是由一位兩個小孩的母親Mina Yoo所一手建立。每當抱著小朋友外出時，她總是碰到「不夠手」的狀況，她並想，如果此時「多一雙手」就好了。因此創造出Lulabop的首款主打商品：The qlipter。新一代的設計，更是功能性大增，成為輕巧便利的時尚配件！\n</div>"
        }
    ]
}
```