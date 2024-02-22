```
{
  "is_enabled": true,
  "license_key": "FPkTBiQYFtamvZBuLs6JTqd1V9/YC/82hbK8OLggystX1tdRwkkTTIxW3Vc0eLmeFo84iGthJlh7fHwuwroHbUPoZ2Lwi0plsafs1wwuvd9lbZBU="
}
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