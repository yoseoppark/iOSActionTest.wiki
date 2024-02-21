```
1. 
{   
    "result": "success",
    "review_result": {
        "ocr_type": "idcard-ssa",             
        "ocr_result": {
            "complete": "true",
            "result_scan_type": "1",          
            "name": "김유스비",               
            "jumin": "9602011234567",       
            "issued_date": "2018.01.28",       
            "region": "서울특별시 마포구청장", 
            "overseas_resident": "false",                 
            "masked_jumin": "960201-1******",
            "id_truth": "FAKE", // "FAKE", "REAL"
            "id_truth_retry_count": 0,
            "birth": "960201"      
        },
        "ocr_origin_image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQIAOwA7AAD...생략...",
        "ocr_masking_image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQIAOwA7AAD...생략...",
        "ocr_face_image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQIAOwA7AAD...생략..."
    }
}


2.
{
    "result": "success",
        "review_result": {
            "ocr_type": "idcard-ssa",
            "ocr_result": {
                "complete": "true",
                "result_scan_type": "2",
                "name": "김유스비",
                "jumin": "9209091234567",
                "driver_number": "11-19-174133-01",
                "issued_date": "2019.01.01",
                "region": "서울남부경찰청장",
                "driver_serial": "",
                "driver_type": "1종보통",
                "start_time": "863356794",
                "end_time": "863358904",
                "aptitude_test_date_start": "",
                "aptitude_test_date_end": "",
                "masked_jumin": "920909-1******",
                "masked_driver_number": "11-19-******-**",
                "id_truth": "FAKE",
                "birth": "920909",
                "is_old_format_driver_number": false
            }
            "ocr_origin_image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQIAOwA7AAD...생략...",
            "ocr_masking_image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQIAOwA7AAD...생략...",
            "ocr_face_image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQIAOwA7AAD...생략...",
            "ssa_mode": true
        }
    }
}

https://thelounge.page.link/UvTx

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