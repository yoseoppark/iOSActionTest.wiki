```

"ocr_result": {
            "complete": "true",
            "result_scan_type": "5-1",
            "name": "HONG USEB",
            "jumin": "123456-1234567",
            "issued_date": "2011.1.1",
            "nationality": "REPUBLIC OF UTOPIA",
            "visa_type": "D-8",
            "name_kor": "",
            "color_point": "6.855603",
            "found_face": "0.945227",
            "found_eye": "2.882047",
            "specular_ratio": "0.000028",
            "start_time": "-1433900796",
            "end_time": "-1433900301",
            "masked_jumin": "1234561******",
            "fd_confidence": "0.000",
            "id_truth": "FAKE",
            "id_truth_retry_count": 0
        },

[7AFCB325-21D2-4B2E-A45C-C0F0B577BA59](https://app.travel-wallet.com/api/v4/advertisement/campaign?inventory_id=PAY_MAIN&uuid=7AFCB325-21D2-4B2E-A45C-C0F0B577BA59)

1. API버전 업데이트 (v4 -> v5)
api/v5/promotion/contents
api/v5/promotion/categories
api/v5/promotion/main-view
2. 모델 변경
Nullable
nodetype inventoryItem의 inventory_item_type이 content인경우
urlLink(String) -> landing_info(type,title,url)
contentLink(String) -> landing_info(type,title,url)
Not nullable
nodetype content_list의 content 데이터
link(String) -> landing_info(type,title,url)
nodetype collection의content 하위 데이터
link(String) -> landing_info(type,title,url)
```