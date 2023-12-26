```

func scrollViewDidEndDecelerating(_ scrollView: UIScrollView) {
    let count = items.count
    
    if scrollView.contentOffset.x == 0 {
      scrollView.setContentOffset(.init(x: Metric.cellWidth * Double(count-2), y: scrollView.contentOffset.y), animated: false)
    }
    if scrollView.contentOffset.x == Double(count-1) * Metric.cellWidth {
      scrollView.setContentOffset(.init(x: Metric.cellWidth, y: scrollView.contentOffset.y), animated: false)
    }
  }

------------------- ✅ Response Success ✅ -------------------
    ✔︎ [200] http://test-dev.travel-wallet.com/api/v1/travel/summary?uuid=EE5E1E51-05FF-4AD0-80AD-5DF1240FF16B
    ✔︎ API: /api/v1/travel/summary
	✔︎ Response Header: 
		Vary: Accept, Origin
		Connection: keep-alive
		X-Frame-Options: SAMEORIGIN
		Status: 200 OK
		Date: Thu, 21 Dec 2023 06:14:46 GMT
		X-Permitted-Cross-Domain-Policies: none
		Cache-Control: no-store, must-revalidate, private, max-age=0
		Referrer-Policy: strict-origin-when-cross-origin
		Content-Encoding: gzip
		Transfer-Encoding: Identity
		Set-Cookie: __profilin=p%3Dt; path=/; HttpOnly; SameSite=Lax
		X-Download-Options: noopen
		X-XSS-Protection: 1; mode=block
		X-MiniProfiler-Original-Cache-Control: max-age=0, private, must-revalidate
		Content-Type: application/json; charset=utf-8
		X-MiniProfiler-Ids: 3nzrimyyarbh979utrqm,5yz4cmt41xnqfngfh0eb,tvncjlufuwe1xkhgx1sz,b6cxcu8wivqut60y4xur,an2opkzqmm37tvfbt0jz,l0mgx1tindedcwm3a9ud,ly6okeji90637tesg2jc,2iqzyhjuif5an2mjfe3n,w82372j6rx4j16lrl0kb,q3fledmox5myqu56j7q,2wom3tcq0ky65mqwq43k,jpyk1tf9g03ehhd9ec7k,53401y5gb3qope6r0xcn,9iheuab7f3y1fnygce3d,uwk0baz30mz6phbmrbas,c75crpqv4a8zs3l05ly6,rdpcow5g79c41szvszz9,271uyp1rvpst31555sfx,ng7sfjzucad99ve2l3qy,xdb114ycpu3a3hg5cmgx
		X-Request-Id: efd7ee5c-7a18-4f34-b00c-fa506342e0cb
		X-Content-Type-Options: nosniff
		X-Runtime: 0.067769
	✔︎ Response Data:
		{
  "code" : 2000,
  "data" : [
    {
      "description" : "환전? 결제? 카드 한 장으로 고민 해결!",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/promotions\/wooricard\/woori_small.png",
      "id" : 19,
      "landing_title" : "해외여행 체크리스트 확인하셨나요?",
      "landing_type" : "EXTERNAL",
      "landing_url" : "http:\/\/wooricard-ad.com\/travelwalletwrcard?canvasser=88930082&utm_source=travelwalle[…]_medium=in_app&utm_campaign=credit&utm_content=in_app_banner",
      "provider_name" : "우리카드 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/www.travel-wallet.com\/promotions\/wooricard\/woori_travel_banner.jpg",
      "title" : "우리카드 url 테스트"
    },
    {
      "description" : "최대 3만원, 포인트 지급처: 트래블월렛",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_chubb.png",
      "id" : 1,
      "landing_title" : "",
      "landing_type" : "EXTERNAL",
      "landing_url" : "https:\/\/www.acedirect.co.kr\/jsp\/directM\/travel\/travelwallet.jsp?utm_source=travelwallet&utm_medium=affiliate&utm_campaign=ota_travelwallet",
      "provider_name" : "에이스손해보험 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_chubb_thumbnail.png",
      "title" : "Chubb해외여행보험 가입하면, 트래블월렛 포인트로 보험료 10% 페이백"
    },
    {
      "description" : "트래블월렛 회원 추가 할인 혜택+포인트적립",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_travelmate.png",
      "id" : 2,
      "landing_title" : "We Make Your Trip !",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/f39e6dd3-c21b-4b36-bd19-838cb9f03420",
      "provider_name" : "여행 준비는 트래블메이트",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_travelmate_thumbnail.png",
      "title" : "We Make Your Trip !"
    },
    {
      "description" : "VIP 할인과 스페셜 혜택으로 더 신나는 쇼핑 홀리데이",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_bicestercollection.png",
      "id" : 3,
      "landing_title" : "비스터컬렉션 X 트래블월렛",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/bicestercollection",
      "provider_name" : "비스터컬렉션 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_bicestercollection_thumbnail.png",
      "title" : "유럽 명품 쇼핑의 성지, 비스터 컬렉션 빌리지"
    },
    {
      "description" : "호텔 6% ∙ 액티비티 3% ∙ 항공 1% 캐시백",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_trip_dot_com.png",
      "id" : 4,
      "landing_title" : "전세계 호텔 ∙ 액티비티 ∙ 항공권 할인",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/tripcom",
      "provider_name" : "Trip.com X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_trip_dot_com_thumbnail.png",
      "title" : "전세계 호텔 ∙ 액티비티 ∙ 항공권 할인"
    },
    {
      "description" : "웰컴드링크 & 무료마사지 & F&B할인",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_seasandsun.png",
      "id" : 5,
      "landing_title" : "트래블월렛 예약 한정 특전",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/seasandsunresort",
      "provider_name" : "Sea Sand Sun Resort X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_seasandsun_thumbnail.png",
      "title" : "트래블월렛 예약 한정 특전"
    },
    {
      "description" : "트래블월렛 고객 한정 마사지&스파 할인",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_bhawaspa.png",
      "id" : 6,
      "landing_title" : "방콕에서 럭셔리 힐링을 찾는다면, Bhawa",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/bhawaspa",
      "provider_name" : "바와스파 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_bhawa_thumbnail.png",
      "title" : "방콕에서 럭셔리 힐링을 찾는다면, Bhawa"
    },
    {
      "description" : "트래블월렛 고객 한정 F&B 최대 20%할인",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_aquaresort.png",
      "id" : 7,
      "landing_title" : "이번 여름은 사이판으로 가요",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/aquaresortclubsaipan",
      "provider_name" : "Saipan Aqua Resort X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_aqua_resort_thumbnail.png",
      "title" : "이번 여름은 사이판으로 가요"
    },
    {
      "description" : "트래블월렛 고객은 최대 17%할인",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_biccamera.png",
      "id" : 8,
      "landing_title" : "Bic Camera x 트래블월렛",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/biccamera",
      "provider_name" : "Bic Camera x 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_biccamera_thumbnail.png",
      "title" : "일본에서 쇼핑은 빅 카메라에서 완료!"
    },
    {
      "description" : "WiFi & USIM & eSIM 바로 예약하기",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_dosirak.png",
      "id" : 9,
      "landing_title" : "",
      "landing_type" : "EXTERNAL",
      "landing_url" : "https:\/\/www.travel-wallet.com\/promotions\/wifidosirak.html",
      "provider_name" : "도시락 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_dosirak_thumbnail.png",
      "title" : "해외 데이터 무제한 도시락 챙기셨어요?"
    },
    {
      "description" : "트래블월렛 고객 특가 제공",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_hotelpass.png",
      "id" : 10,
      "landing_title" : "",
      "landing_type" : "EXTERNAL",
      "landing_url" : "https:\/\/mcp.hotelpass.net:44013\/search.asp?cp_agent=travelwallet",
      "provider_name" : "호텔패스 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_hotelpass_thumbnail.png",
      "title" : "여행준비는 호텔부터!"
    },
    {
      "description" : "병원예약 + 의료비 지불보증 + 의료통역 + 24시간 알람센터",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_assist.png",
      "id" : 11,
      "landing_title" : "",
      "landing_type" : "EXTERNAL",
      "landing_url" : "https:\/\/www.travel-wallet.com\/promotions\/assistcard.html",
      "provider_name" : "어시스트카드 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_assist_thumbnail.png",
      "title" : "해외여행자보험 10% 캐시백 제공"
    },
    {
      "description" : "섬부터 사막까지 함께가는 나만의 여행 동반자",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_hertz.png",
      "id" : 12,
      "landing_title" : "",
      "landing_type" : "EXTERNAL",
      "landing_url" : "https:\/\/link.hertz.com\/link.html?id=67508&LinkType=HZKR&TargetType=Homepage",
      "provider_name" : "허츠렌트카 x 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_hertz_thumbnail.png",
      "title" : "로드트립의 든든한 친구 허츠(Hertz)"
    },
    {
      "description" : "트래블월렛 회원 추가 할인 혜택 제공",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_donquixote.png",
      "id" : 13,
      "landing_title" : "쇼핑의 보물섬, 일본 최대 잡화점 돈키호테",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/fae9352d-517c-4a37-9ced-1c85277a4cbe",
      "provider_name" : "돈키호테 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_dongki_thumbnail.png",
      "title" : "쇼핑의 보물섬, 일본 최대 잡화점 돈키호테"
    },
    {
      "description" : "에어알로 eSIM 최대 17% 더 저렴하게",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_airalo.png",
      "id" : 14,
      "landing_title" : "해외여행의 편리한 데이터 친구",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/ced4169d-c782-41b9-8c34-a3dae2bc2692",
      "provider_name" : "에어알로 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_airalo_thumbnail.png",
      "title" : "해외여행의 편리한 데이터 친구"
    },
    {
      "description" : "테마파크 ∙ 레스토랑 ∙ 아쿠아리움 등 50개 이상 여행상품",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_kkday.png",
      "id" : 15,
      "landing_title" : "국내외 여행상품 5% 할인 쿠폰 제공",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/7e8618b3-59ff-4724-b00f-543b3ae27097",
      "provider_name" : "KKDAY X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_kk_day_thumbnail.png",
      "title" : "국내외 여행상품 5% 할인 쿠폰 제공"

    },
    {
      "description" : "지급 Tiqets.com 에서 구매하시면 5% 할인쿠폰 증정",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_tiqets.png",
      "id" : 16,
      "landing_title" : "관광지, 액티비티, 전시회부터 당일투어까지!",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/tiqets",
      "provider_name" : "Tiqets.com X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_tiqets_thumbnail.png",
      "title" : "관광지, 액티비티, 전시회부터 당일투어까지!"
    },
    {
      "description" : "트래블월렛 회원 전용 적립금 매일 100만원 + 최대 20% 할인 등급 UP!",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_shilla.png",
      "id" : 17,
      "landing_title" : "신라면세점 특별혜택 & 쿠폰 제공",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travelwallet.notion.site\/6cd3350094454d6f8cfe1cf3e130e53e?pvs=4",
      "provider_name" : "신라면세점 X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_shilla_thumbnail.png",
      "title" : "신라면세점 특별혜택 & 쿠폰 제공"
    },
    {
      "description" : "트래블월렛 회원 전 품목 5%할인 + 12% 택스리펀",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_printemps.png",
      "id" : 18,
      "landing_title" : "파리에서 만나는 첫번째 럭셔리",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/travel-wallet-help.oopy.io\/d5a87314-81f7-4a52-acdd-805dd99c6aba",
      "provider_name" : "PRINTEMPS PARIS X 트래블월렛",
      "thumbnail_img_url" : "https:\/\/storage.googleapis.com\/www.travel-wallet.com\/images\/travel_data\/img_main_printemps_thumbnail.png",
      "title" : "파리에서 만나는 첫번째 럭셔리"
    },
    {
      "description" : "설명",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_lafayette.png",
      "id" : 20,
      "landing_title" : "랜딩제목",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/naver.com",
      "provider_name" : "제공자",
      "thumbnail_img_url" : "https:\/\/www.travel-wallet.com\/images\/travel_data\/ic_main_lafayette.png",
      "title" : "제목"
    },
    {
      "description" : "test",
      "icon_img_url" : "https:\/\/www.travel-wallet.com\/images\/shopping\/special_promo\/0630_1.png",
      "id" : 21,
      "landing_title" : "test",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/www.travel-wallet.com\/images\/shopping\/special_promo\/0630_1.png",
      "provider_name" : "test",
      "thumbnail_img_url" : "https:\/\/www.travel-wallet.com\/images\/shopping\/special_promo\/0630_1.png",
      "title" : "test"
    },
    {
      "description" : "asdfasdf",
      "icon_img_url" : "https:\/\/www.asdfsdfdfdf.com",
      "id" : 23,
      "landing_title" : "asdf",
      "landing_type" : "INTERNAL",
      "landing_url" : "https:\/\/www.asdfsdfdfdf.com",
      "provider_name" : "asdf",
      "thumbnail_img_url" : "https:\/\/www.asdfsdfdfdf.com",
      "title" : "asdfasdf"
    }
  ],
  "message" : "정상"
}


landingURL
"http://wooricard-ad.com/travelwalletwrcard?canvasser=88930082&utm_source=travelwalle[…]_medium=in_app&utm_campaign=credit&utm_content=in_app_banner"

iOS에서 url Encoding처리 후
"http://wooricard-ad.com/travelwalletwrcard?canvasser=88930082&utm_source=travelwalle%5B%E2%80%A6%5D_medium=in_app&utm_campaign=credit&utm_content=in_app_banner"

서버에서 제대로 내려줘야할듯, 앱에서 url encoding하면 문제가 발생함 > 애플에서 #abc와 같이 이벤트 체킹을 하려고햇으나 url인코딩이 되며 #abc가 변형되며 제대로 수집이 불가능했음




https%3A//travel-wallet-help.oopy.io/f39e6dd3-c21b-4b36-bd19-838cb9f03420

https%3A//www.acedirect.co.kr/jsp/directM/travel/travelwallet.jsp?utm_source%3Dtravelwallet%26utm_medium%3Daffiliate%26utm_campaign%3Dota_travelwallet

https://www.acedirect.co.kr/jsp/directM/travel/travelwallet.jsp?utm_source=travelwallet&utm_medium=affiliate&utm_campaign=ota_travelwallet

https://travel-wallet-help.oopy.io/rewards 

Ⓓⓔⓥ Ⓑⓔⓣⓐ
[본인인증-가입] AccountAuthSMSVerificationReactor
- gender.decrypted: 성별
- token.decrypted: 토큰

[본인인증-수정] EditUserInfoAuthSMSVerificationReactor
- gender.decrypted: 성별

[기가입1원인증체크] AuthPennyCodeVerificationReactor
- token.decrypted: 토큰

[신분증 인증] IdentificationViewController
- korIDNum.decrypted
- firstRrn.decryptedNoIV
- lastRrn[0].decryptedNoIV
- lastRrn.enumerated()
- numbers.map { $0.decryptedNoIV }
- let licenseNumbers = numbers.map { $0.decryptedNoIV }.joined()

[신분증 인증] EncryptScanResult
- self.korIDNum = korIDNum.encrypted

[카드발급-모바일] IssueMobileCardReactor
- users.encryptedPhone.decrypted

[카드발급-실물] IssueICCardReactor
- let phone = users.encryptedPhone.decrypted

[재발송-1.0유저] ResendCardViewController
- let phone = TWManager.shared.user.encryptedPhone.decrypted

[카드정보확인-모바일] CardInfoViewController
- encryptedCVC.decrypted

[카드암호 변경] CardPasswordSetReactor
- let decryptedPassword = enteredPassword.map { $0.decryptedNoIV }
- enteredPassword.append(number.encryptedNoIV)

[카드암호 변경의 확인화면] CardPasswordAssessReactor
- enteredPassword.append(number.encryptedNoIV)

[패스워드관련] PasswordEncryption
- encryptedBirthday.decrypted
- TWManager.shared.user.encryptedPhone.decrypted

```