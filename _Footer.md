```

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
            "color_point": "6.214547",
            "found_face": "0.000000",        
            "found_eye": "0.000000",        
            "specular_ratio": "0.000009",
            "start_time": "862086955",      
            "end_time": "862087428",
						"masked_jumin": "960201-1******",
						"fd_confidence": "0.000",
            "id_truth": "FAKE",
            "id_truth_retry_count": 0,
            "birth": "960201"                    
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