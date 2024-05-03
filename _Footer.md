```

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