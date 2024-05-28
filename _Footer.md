```


프로필 조회	V1.0	소셜,프로필	GET	/api/social/v1.0/users/{target_user_id}/profiles
프로필 간편 조회	V1.0	소셜,프로필	GET	/api/social/v1.0/users/{target_user_id}/simple-profiles
닉네임 유효성 확인	V1.0	소셜,프로필	GET	/api/social/v1.0/users/check-nicknames?nickname={nickname}
가맹점 평가 작성	V1.0	가맹점 평가,소셜	POST	/api/social/v1.0/merchants/reviews
가맹점 평가 작성	V1.0	가맹점 평가,소셜	PUT	/api/social/v1.0/merchants/reviews/{review_id}
가맹점 평가 상세 조회	V1.0	가맹점 평가,소셜,프로필	GET	/api/social/v1.0/merchants/reviews/{review_id}
가맹점 평가 목록 조회	V1.0	가맹점 평가,소셜,프로필	GET	/api/social/v1.0/users/{target_user_id}/merchants/reviews
가맹점 카테고리 조회	V1.0	가맹점 평가,소셜	GET	/api/social/v1.0/merchants/categories
가맹점 정보 조회	V1.0	가맹점 평가,소셜,이용내역	GET	/api/social/v1.0/merchants/search?wallet_history_id={wallet_history_id}
전체 게시글 전체 조회	V1.0	소셜,전체	GET	/api/social/v1.0/posts
모임 게시글 작성	V1.0	모임게시글,소셜	POST	/api/social/v1.0/group-posts
모임 게시글 상세 조회	V1.0	모임게시글,소셜	GET	/api/social/v1.0/group-posts/{post_id}
모임 게시글 수정	V1.0	모임게시글,소셜	PUT	/api/social/v1.0/group-posts/{post_id}
모임 게시글 삭제	V1.0	모임게시글,소셜	DELETE	/api/social/v1.0/group-posts/{post_id}
모임 게시글 카테고리 조회	V1.0	모임게시글,소셜	GET	/api/social/v1.0/group-posts/categories
모임 게시글 지역/도시 정보 조회	V1.0	모임게시글,소셜	GET	/api/social/v1.0/group-posts/cities
첨부 이미지 업로드 URL 가져오기	V1.0	모임게시글,소셜,프로필	POST	/api/drive/v1.0/images/generate-upload-url
게시글 댓글 조회	V1.0	댓글,모임게시글,소셜	GET	/api/social/v1.0/group-posts/{post_id}/comments
모임 참여	V1.0	모임,소셜	POST	/api/social/v1.0/groups/{group_id}/members
모임에서 나가기	V1.0	모임,소셜	DELETE	/api/social/v1.0/groups/{group_id}/members/{user_id}
모임 상세 조회	V1.0	모임,소셜	GET	/api/social/v1.0/groups/{group_id}
사용자 차단(#3)	V1.0	모임,소셜	POST	/api/social/v1.0/users-block
모임 상태 변경	V1.0	모임,소셜	PUT	/api/social/v1.0/groups/{group_id}/status
댓글 목록 조회	V1.0	댓글,모임게시글,소셜	GET	/api/social/v1.0/group-posts/{post_id}/comments
댓글 작성	V1.0	댓글,모임게시글,소셜	POST	/api/social/v1.0/group-posts/{post_id}/comments
댓글 상세 조회	V1.0	댓글,소셜	GET	/api/social/v1.0/comments/{comment_id}
댓글 수정	V1.0	댓글,소셜	PUT	/api/social/v1.0/comments/{comment_id}
댓글 삭제	V1.0	댓글,소셜	DELETE	/api/social/v1.0/comments/{comment_id}
답글 목록 조회	V1.0	답글,소셜	GET	/api/social/v1.0/comments/{comment_id}/replies
답글 작성	V1.0	답글,소셜	POST	/api/social/v1.0/comments/{comment_id}/replies
답글 수정	V1.0	답글,소셜	PUT	/api/social/v1.0/replies/{reply_id}
답글 삭제	V1.0	답글,소셜	DELETE	/api/social/v1.0/replies/{reply_id}
신고 하기(#3)	V1.0	#3,가맹점 평가,답글,댓글,모임게시글,소셜,신고	POST	/api/social/v1.0/reports
신고 사유 조회(#3)	V1.0	소셜,신고	GET	/api/social/v1.0/reports/reasons
N빵 그룹 최대 인원 수 조회(#3)	V1.0	N빵,모임,소셜	GET	/api/payment/v1.0/groups/max-members
N빵 그룹 생성 및 초대장 보내기(#3)	V1.0	N빵,소셜	POST	/api/payment/v1.0/group-invitations
N빵 그룹 생성	V1.0	N빵	POST	/api/payment/v1.0/groups
N빵 그룹 초대하기	V1.0	N빵,대표자	POST	/api/payment/v1.0/groups/{group_id}/invitations
N빵 결제 그룹 목록 조회	V1.0	N빵,대표자,참여자	GET	/api/payment/v1.0/groups
N빵 그룹 상세 조회	V1.0	N빵,대표자,참여자	GET	/api/payment/v1.0/groups/{group_id}
N빵 그룹 수정(내보내기, 활성/비활성)	V1.0	N빵,대표자	PUT	/api/payment/v1.0/groups/{group_id}
N빵 그룹 참여하기	V1.0	N빵,참여자	POST	/api/payment/v1.0/groups/{group_id}/members
N빵 그룹 삭제 또는 나가기	V1.0	N빵,참여자	DELETE	/api/payment/v1.0/groups/{group_id}/members
N빵 그룹 결제 금액 승인하기	V1.0	N빵,참여자	PUT	/api/payment/v1.0/groups/{group_id}/approve
N빵 그룹 결제 금액 거부하기	V1.0	N빵,참여자	PUT	/api/payment/v1.0/groups/{group_id}/reject
N빵 그룹 직접 입력 결제 취소하기	V1.0	N빵,대표자,참여자	PUT	/api/payment/v1.0/groups/{group_id}/cancel
N빵 그룹 직접 입력 결제 상태 조회	V1.0	N빵,대표자,참여자	GET	/api/payment/v1.0/groups/{group_id}/status
N빵 그룹 직접 입력 승인 요청하기	V1.0	N빵,대표자	POST	/api/payment/v1.0/groups/{group_id}/approval-requests
N빵 그룹 정보 삭제	V1.0	N빵	DELETE	/api/payment/v1.0/groups/{group_id}
N빵 그룹 간단 조회	V1.0	N빵	GET	/api/payment/v1.0/groups/{group_id}/simple





nicknameChangePeriod
------------------- ⭐️ Request ⭐️ -------------------
    ✔︎ [POST] http://test-dev.travel-wallet.com/api/v6/users/296/cards/ic
    ✔︎ API: /api/v6/users/296/cards/ic
	✔︎ Request Header: 
		tw-client-app-version: 2.25.0
		tw-client-device: iPhone 15
		Authorization: Bearer BiY7yBpn8UseMCbheMrLxc6F
		tw-client-uuid: 273AC3A1-B5F7-4790-827D-698B1F9C344B
		Content-Type: application/json
		tw-client-os-version: 17.0.2
		tw-client-os: ios
	✔︎ Request Data:
		{
  "card_terms_agreement" : true,
  "fintech_num" : "120211214688932223780631",
  "immigration_inquiry_agreement" : true,
  "location_terms_agreement" : true,
  "password" : "dAaTaDGdsqlDDnaYi+Lm2g==$fnlqH9QyMjY1lmK+QwqQLA==$txZ9lO2ySC\/hGP5fclzc5w==$fnlqH9QyMjY1lmK+QwqQLA==$txZ9lO2ySC\/hGP5fclzc5w==",
  "personal_info_agreement" : true,
  "place_type" : "SPOT",
  "spot_code" : "52"
}


------------------- ✅ Response Success ✅ -------------------
    ✔︎ [200] http://test-dev.travel-wallet.com/api/v6/users/296/cards/ic
    ✔︎ API: /api/v6/users/296/cards/ic
	✔︎ Response Header: 
		X-Runtime: 0.358767
		Content-Encoding: gzip
		Referrer-Policy: strict-origin-when-cross-origin
		X-MiniProfiler-Ids: y0wbc5ymxautzvhy7m58,fhpanjm1j682lnd4ihlw,9jn5mnothhjdki3omrqn,npo2ubi94fv36suubeil,dvc72vmxlgj9dnr3auw3,b7d6114gqk258169oalv,g54kew0ujexrki1o8xkq,2pcdg08mrvlwkjmjmv0d,dcoe0abr8g00rcl9c7ay,vezj91hiqn1tex9vn50w,93rdzb7f0j312d528w0p,nhk03d26i7u2e1xe0mui,pp7spa5ahbkekqe087mf,rkvuoi1v4cd728mogglj,41lo8iny76lt23p9qxm,5jlvnsobxu3iqg3fc120,kktzcwzzbg3pmjiy1v19,su667rf8bqj99ok0g9ok,2fam3cundpnyfu53p91a,pftsnhqkae8sxfqduaac
		Set-Cookie: __profilin=p%3Dt; path=/; HttpOnly; SameSite=Lax
		X-Download-Options: noopen
		Status: 200 OK
		X-Permitted-Cross-Domain-Policies: none
		Content-Type: application/json; charset=utf-8
		Transfer-Encoding: Identity
		Date: Tue, 14 May 2024 07:51:39 GMT
		Vary: Accept, Origin
		X-Content-Type-Options: nosniff
		X-XSS-Protection: 1; mode=block
		X-Frame-Options: SAMEORIGIN
		X-Request-Id: 4850849a-5e6b-4990-94f2-54414d5e205a
		X-MiniProfiler-Original-Cache-Control: max-age=0, private, must-revalidate
		Cache-Control: no-store, must-revalidate, private, max-age=0
		Connection: keep-alive
	✔︎ Response Data:
		{
  "code" : 3000,
  "message" : "비정상적인 타입입니다."
}


"address_info" : {
    "address" : "서울 마포구 하늘공원로 95 탐방객안내소",
    "address_detail" : "12동",
    "address_type" : "R",
    "zip_code" : "03900"
  },
  "card_terms_agreement" : true,
  "fintech_num" : "120211214688932213053999",
  "immigration_inquiry_agreement" : true,
  "location_terms_agreement" : true,
  "password" : "RquUQ94JnWTUH+BUzetiYQ==$aNc2nMsz1bsvk4U1TQ2cXg==$VchoTdGtCDyRJ8KVi5\/6dg==$aNc2nMsz1bsvk4U1TQ2cXg==$VchoTdGtCDyRJ8KVi5\/6dg==",
  "personal_info_agreement" : true,
  "place_type" : "HOME"



tableView.contentOffset.y >= (tableView.contentSize.height - tableView.frame.size.height) 

"ChIJiRwyx9RZwokRlazdP3HDhSQ"

extension String {

    init?(htmlEncodedString: String) {

        guard let data = htmlEncodedString.data(using: .utf8) else {
            return nil
        }

        let options: [NSAttributedString.DocumentReadingOptionKey: Any] = [
            .documentType: NSAttributedString.DocumentType.html,
            .characterEncoding: String.Encoding.utf8.rawValue
        ]

        guard let attributedString = try? NSAttributedString(data: data, options: options, documentAttributes: nil) else {
            return nil
        }

        self.init(attributedString.string)

    }

}

•

위치기반서비스 이용약관 URL
운영 - https://www.travel-wallet.com/docs/location_service_terms
개발 - https://web-test.t-wal.com/docs/location_service_terms
커뮤니티서비스 이용약관 URL
운영 - https://www.travel-wallet.com/docs/community_service_terms
개발 - https://web-test.t-wal.com/docs/community_service_terms


error: Optional(Error Domain=WKErrorDomain Code=4 "JavaScript 예외가 발생했습니다" UserInfo={WKJavaScriptExceptionLineNumber=1, WKJavaScriptExceptionMessage=TypeError: undefined is not an object (evaluating 'window.webkit.messageHandlers.changePositionByLatLng.postMessage'), WKJavaScriptExceptionColumnNumber=53, WKJavaScriptExceptionSourceURL=https://web-contents-dev.t-wal.com/map/view, NSLocalizedDescription=JavaScript 예외가 발생했습니다})



▿ Optional<Error>
  - some : Error Domain=WKErrorDomain Code=4 "JavaScript 예외가 발생했습니다" UserInfo={WKJavaScriptExceptionLineNumber=0, WKJavaScriptExceptionMessage=TypeError: undefined is not an object, WKJavaScriptExceptionColumnNumber=0, NSLocalizedDescription=JavaScript 예외가 발생했습니다}

window.webkit.messageHandlers.changePositionByPlaceId.postMessage(‘ChIJgUbEo8cfqokR5lP9_Wh_DaM’);

Cannot launch '/private/var/containers/Bundle/Application/6E965F42-BD80-450D-A1B5-3A6A2D6DF421/TestDev.app': failed to get the task for process -1

Previous preparation error: The developer disk image could not be mounted on this device.. A networking error occurred.

"https://talkimg.imbc.com/TVianUpload/tvian/TViews/image/2023/06/12/fe441b4a-fbdf-4594-a86d-8b8b2b64d85c.jpeg",
"https://dimg.donga.com/wps/NEWS/IMAGE/2023/12/23/122755216.2.jpg",
"https://img.etoday.co.kr/pto_db/2023/06/20230612091601_1893880_600_748.jpg",
"https://pds.joongang.co.kr/news/component/htmlphoto_mmdata/202311/15/5bbcb240-733e-484f-9880-dc18c86582f4.jpg",
"https://news.nateimg.co.kr/orgImg/sw/2023/10/03/20231003517816.jpg"

https://i.namu.wiki/i/dO7R3bWVtOdGAAqtF9tYtfkgnHa9KqpeheiWdMtq8kO6YvtgYr2_IHxRKD0Stx4nMTgVtO7glYt-btzuKDes2X43QN3hjbbWdaAr9zg1QqZMin0CBnj8ZIMqj8IWu4EERyH8TddpZmq2wb6Sj8Cb6Q.svg

37.504487 / 경도(Longitude) : 127.048957

lazy var imageScrollView = UIScrollView().then {
    $0.translatesAutoresizingMaskIntoConstraints = false
    $0.isPagingEnabled = true
    $0.showsHorizontalScrollIndicator = false
    $0.delegate = self
  }

  private let imagePageControl = UIPageControl().then {
    $0.translatesAutoresizingMaskIntoConstraints = false
    $0.currentPage = 0
    $0.pageIndicatorTintColor = UIColor(red: 255/255, green: 255/255, blue: 255/255, alpha: 0.5)
    $0.currentPageIndicatorTintColor = .white
    $0.hidesForSinglePage = true
  }

private let imageNumberLabel = UILabel().then {
    $0.translatesAutoresizingMaskIntoConstraints = false
    $0.backgroundColor = UIColor(red: 34/255, green: 34/255, blue: 34/255, alpha: 0.5)
    $0.layer.cornerRadius = 14
    $0.clipsToBounds = true
    $0.text = "0/1"
    $0.font = .systemFont(ofSize: 12, weight: .semibold)
    $0.textColor = .white
  }

func setImageSlider(images: [String]) { // scrolliVew에 imageView 추가하는 함수
    for index in 0..<images.count {

      let imageView = UIImageView()
      imageView.image = UIImage(named: images[index])
      imageView.contentMode = .scaleAspectFit
      imageView.layer.cornerRadius = 5
      imageView.clipsToBounds = true

      let xPosition = self.contentView.frame.width * CGFloat(index)

      imageView.frame = CGRect(x: xPosition,
                               y: 0,
                               width: self.contentView.frame.width,
                               height: self.contentView.frame.width)

      imageScrollView.contentSize.width = self.contentView.frame.width * CGFloat(index+1)
      imageScrollView.addSubview(imageView)
    }
  }

extension FeedListCell: UIScrollViewDelegate { 
  func scrollViewDidScroll(_ scrollView: UIScrollView) { // scrollView가 스와이프 될 때 발생 될 이벤트
    self.imagePageControl.currentPage = Int(round(imageScrollView.contentOffset.x / UIScreen.main.bounds.width))
    self.imageNumberLabel.text = "\(imagePageControl.currentPage)/\(imagePageControl.numberOfPages)"
  }
}

```