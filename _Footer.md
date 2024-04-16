```
http://test.travel-wallet.com/api/v4/users/296/wallet-histories?end_date=2024-04-15&limit=10&order_type=LATEST&start_date=2023-04-16&transfer_type%5B%5D=ALL&uuid=A4E06A17-3952-4D55-9EC5-0631FC5D6ECD
    ✔︎ API: /api/v4/users/296/wallet-histories
	✔︎ Response Header: 
		Date: Tue, 16 Apr 2024 01:42:59 GMT
		Status: 200 OK
		Content-Type: application/json; charset=utf-8
		X-Content-Type-Options: nosniff
		X-XSS-Protection: 1; mode=block
		X-Download-Options: noopen
		Cache-Control: max-age=0, private, must-revalidate
		Referrer-Policy: strict-origin-when-cross-origin
		X-Request-Id: 24cbdbbe-a223-4599-aac4-e3b8123fe3c3
		Connection: keep-alive
		Etag: W/"c8649ca7637f1b7c2d026cc8a1321355"
		X-Frame-Options: SAMEORIGIN
		X-Permitted-Cross-Domain-Policies: none
		Transfer-Encoding: Identity
		Vary: Origin
		Content-Encoding: gzip
		X-Runtime: 0.041094
	✔︎ Response Data:
		{
  "code" : 3000,
  "message" : "기간은 1년 미만으로만 조회가 가능합니다."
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