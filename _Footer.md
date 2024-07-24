```
------------------- ⭐️ Request ⭐️ -------------------
    ✔︎ [GET] http://dev-rails2.travel-wallet.com/api/v4/users/296/ars-auth/201211553568H2Q?uuid=A4E06A17-3952-4D55-9EC5-0631FC5D6ECD
    ✔︎ API: /api/v4/users/296/ars-auth/201211553568H2Q
	✔︎ Request Header: 
		tw-client-app-version: 2.30.0
		tw-client-device: iPhone 13
		Content-Type: application/json
		tw-client-os: ios
		Authorization: Bearer MVPrggytAZcS6y3q4kvfGVRn
		tw-client-uuid: A4E06A17-3952-4D55-9EC5-0631FC5D6ECD
		tw-client-os-version: 16.1.2

------------------- ✅ Response Success ✅ -------------------
    ✔︎ [200] http://dev-rails2.travel-wallet.com/api/v4/users/296/ars-auth/201211553568H2Q?uuid=A4E06A17-3952-4D55-9EC5-0631FC5D6ECD
    ✔︎ API: /api/v4/users/296/ars-auth/201211553568H2Q
	✔︎ Response Header: 
		Content-Encoding: gzip
		X-XSS-Protection: 1; mode=block
		Content-Type: application/json; charset=utf-8
		X-MiniProfiler-Ids: 9bv579b880qskqw8so7f,bowri99lcjtvk16wtwzm,5d15ldjwqtbyx8svozq6,3xjixjuhpngxtjo701a6,j0835470fyeqs7ibj7gz,p19echvnbmgguus39ldo,y8o9m81svya8tfz9nqnb,q4n1kb1s2b8wgmwjyl8b,do6i4t2uhi1g001985ve,2lhn1islko3udnuwdh0h,f4sirgw4vxb9vou70iw3,ec2o775s41gvgvmkrdsg,uaa7a6krreqvlvw0o5p,34vanc0huzbbhynr4xbd,k37jnhb104l71a7sq03u,22om1jasa4hh06yb2n6p,8298tlt3t27nw3f8zhq2,jkannzs6i7281ww44z72,7auv9n1p2af9q79inglp,2xeedez5f3m2h7fczxez
		Connection: keep-alive
		X-Request-Id: aaf4765f-0487-4462-82c7-59148ce90362
		Cache-Control: no-store, must-revalidate, private, max-age=0
		Date: Wed, 24 Jul 2024 06:54:01 GMT
		X-MiniProfiler-Original-Cache-Control: max-age=0, private, must-revalidate
		X-Runtime: 0.176364
		Referrer-Policy: strict-origin-when-cross-origin
		X-Permitted-Cross-Domain-Policies: none
		X-Frame-Options: SAMEORIGIN
		X-Content-Type-Options: nosniff
		Status: 200 OK
		X-Download-Options: noopen
		Vary: Origin
		Transfer-Encoding: Identity
		Set-Cookie: __profilin=p%3Dt; path=/; HttpOnly; SameSite=Lax
	✔︎ Response Data:
		{
  "code" : 2000,
  "data" : {
    "fintech_use_num" : "",
    "is_penny_test_needed" : false,
    "status" : 1
  },
  "message" : "정상"
}


 public extension UIImage {

  /**
   Returns image with size 1x1px of certain color.
   */
 class func imageWithColor(color : UIColor) -> UIImage? {
    let rect = CGRect(x: 0, y: 0, width: 1, height: 1)
    UIGraphicsBeginImageContext(rect.size)
    let context = UIGraphicsGetCurrentContext()

    context?.setFillColor(color.cgColor)

    context?.fill(rect)

    let image = UIGraphicsGetImageFromCurrentImageContext()
    UIGraphicsEndImageContext()

    return image
}

 }
------------------- ✅ Response Success ✅ -------------------
    ✔︎ [200] http://test-dev.travel-wallet.com/api/v4/users/296/card/6399898
    ✔︎ API: /api/v4/users/296/card/6399898
	✔︎ Response Header: 
		X-MiniProfiler-Original-Cache-Control: max-age=0, private, must-revalidate
		Vary: Origin
		Cache-Control: no-store, must-revalidate, private, max-age=0
		Transfer-Encoding: Identity
		Referrer-Policy: strict-origin-when-cross-origin
		Connection: keep-alive
		X-Frame-Options: SAMEORIGIN
		X-Permitted-Cross-Domain-Policies: none
		X-XSS-Protection: 1; mode=block
		Status: 200 OK
		X-MiniProfiler-Ids: tk6hhy8jjibf3r2og7o5,4nbz3hn8at8zzgxnrczd,3vsfezli20gvoi94jbwv,lw9jc4g8pfcaxabco024,kh23g8hjzx95hrgge003,zjti6pf61er1qggfllb1,yjlrf5koz8jarkp1ddtx,nr3onkjqv1lr87yixhb4,pzc6ntb193qj6iy14br3,yqkfhg5mcjwn5cs0y2xx,jsmu3rslbvj9ktnuhih9,10rbeyt64mblq7qld7lb,vf0t8a1hldcc1m2tarjv,i600z1way0z94v0sh998,tprzgxzwzp4trrfejprr,flzj7w937jrfmcgwxi05,tex265ztdt8g2b4a5qzj,wd71gw13bjsia9a4udj1,tsif0ndebwytce3pqrsu,resfhpustdtyqa3hx6ar
		Date: Tue, 23 Jul 2024 08:18:12 GMT
		Content-Type: application/json; charset=utf-8
		Content-Encoding: gzip
		X-Runtime: 0.341705
		Set-Cookie: __profilin=p%3Dt; path=/; HttpOnly; SameSite=Lax
		X-Download-Options: noopen
		X-Request-Id: 877c08ea-cb6f-420c-9e6e-18f376be489e
		X-Content-Type-Options: nosniff
	✔︎ Response Data:
		{
  "code" : 9999,
  "message" : "일시적인 문제가 발생했습니다.\n다시 시도하시거나 고객센터로 문의해주세요."
}

#하드코딩
- 카드관리 > 카드 발급 받기 > 카드 발급 화면
- 카드관리 > 실물카드 > 카드 재발급 화면
- 카드관리 > 분실 신고 화면
- 카드관리 > 모바일 > 카드 정보 보기 화면
- 카드관리 > 실물 카드 해지 화면

- 월렛 생성(모바일 카드 발급) 성공 화면에서 하단 애니메이션 들어간 반쪽짜리 카드 이미지
- (실물) 카드 발급 성공화면
- 홈(페이)진입시 하단에 실물카드 제3자 수령 후 미등록시 노출되는 실물카드 등록 유도 화면('실물 카드를 등록해 주세요!')
- 홈(페이)진입시 상단에 모바일 카드만 보유시 노출되는 실물카드 발급 유도 화면('해외여행 떠나기 전에 실물카드를 신청해보세요')

- 카드 선택 화면(실물카드 카드 발급 시 우리카드, 트래블월렛카드 고르는 화면)


#서버
- 카드 조회시 제휴 카드 이미지 조회 << 플래티넘이랑은 상관없음 제휴카드 이미지 조회하는것임


xcrun agvtool next-version -all
xcrun agvtool new-marketing-version 2.0

#!/bin/bash
# This script is designed to increment the build number consistently across all
# targets.

# Navigating to the 'carbonwatchuk' directory inside the source root.
cd "$SRCROOT/$PRODUCT_NAME"

# Get the current date in the format "YYYYMMDD".
current_date=$(date "+%Y%m%d")

# Parse the 'Config.xcconfig' file to retrieve the previous build number. 
# The 'awk' command is used to find the line containing "BUILD_NUMBER"
# and the 'tr' command is used to remove any spaces.
previous_build_number=$(awk -F "=" '/BUILD_NUMBER/ {print $2}' Config.xcconfig | tr -d ' ')

# Extract the date part and the counter part from the previous build number.
previous_date="${previous_build_number:0:8}"
counter="${previous_build_number:8}"

# If the current date matches the date from the previous build number, 
# increment the counter. Otherwise, reset the counter to 1.
new_counter=$((current_date == previous_date ? counter + 1 : 1))

# Combine the current date and the new counter to create the new build number.
new_build_number="${current_date}${new_counter}"

# Use 'sed' command to replace the previous build number with the new build 
# number in the 'Config.xcconfig' file.
sed -i -e "/BUILD_NUMBER =/ s/= .*/= $new_build_number/" Config.xcconfig

# Remove the backup file created by 'sed' command.
rm -f Config.xcconfig-e

mqgs-wgdu-cgrk-jnzw
#!/bin/sh

echo ""
echo ""
echo "============== Start ==============="
echo ""
echo ""
echo ""
echo ""
echo "-------------- 1. Archive --------------"
echo ""
xcodebuild -workspace TravelWallet.xcworkspace \
    -scheme TravelWalletBeta clean archive -configuration release \
    -sdk iphoneos \
    -archivePath "TravelWallet.xcarchive"
echo ""
echo " [Success] archive file path: ./TravelWallet.xcarchive"
echo ""
echo ""
echo ""
echo ""
echo "-------------- 2. Create IPA --------------"
echo ""
echo ""
xcodebuild -exportArchive -archivePath "TravelWallet.xcarchive" \
    -exportOptionsPlist "TravelWallet/exportOptions.plist" \
    -exportPath "TravelWalletIPA"
echo ""
echo " [Success] ipa file path: ./TravelWalletIPA/TravelWallet.ipa"
echo ""
echo ""
echo ""
echo ""
echo "-------------- 3. 아카이브 파일 삭제 --------------"
echo ""
echo ""
rm -r ./TravelWallet.xcarchive
echo ""
echo ""
echo "-------------- 4. NHN AppGuard 적용 --------------"
echo ""
echo ""
./AppGuard-CLI/AppGuard_iOS_CLI -n "TravelWalletIPA/TravelWallet.ipa" -o "ResignedTravelWallet.ipa" -v "0ZdiOVJ9S4CHIzB4" --latestVersion --enterprise --class_obf
echo ""
echo ""
echo "-------------- 5. IPA파일 파일 삭제 --------------"
echo ""
echo ""
rm -r ./TravelWalletIPA
echo ""
echo ""
echo ""
echo "-------------- 6. testflight 업로드 --------------"
echo ""
echo ""
xcrun altool --upload-app -f "out/ResignedTravelWallet.ipa" -type ios -u "yoseop.park@travel-wallet.com" -p "pyul-xegk-jwww-xtyn" --verbose
echo ""
echo ""
echo "-------------- 7. resigned IPA파일 파일 삭제 --------------"
echo ""
echo ""
rm -r ./out
echo ""
echo ""
echo ""
echo ""
echo ""
echo "============== End ==============="
echo ""
echo ""
echo ""
echo ""



박요섭
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/b8ce42c7-7feb-4ab2-a525-5fc13e2816af/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''

최진용
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/a1cb432d-6749-4094-abe6-92f05a66e21f/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''

이정엽
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/1dab2b97-57ed-48e2-b219-807ebab87682/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''

박상권
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/f19c358f-6bba-4bc9-9e01-d00e143d1569/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''

김주환
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/586b7734-22da-47e8-b7b2-94a50adca02d/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''

홍예지
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/741d7455-296b-45e7-9028-f53be6c5d3c4/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''

이병탁
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/0db98581-c9ed-48e8-9cbe-d412adac696b/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''

박홍철
curl -X 'POST' \
  'https://tw2-social-api-dev.t-wal.com/admin/v1.0/members/1d3f7a54-ec92-439f-9015-49302ed43425/reports/policy-limits:release' \
  -H 'accept: */*' \
  -d ''



"01HZKDY99NZBRTG8XDM2DN4N0N"

------------------- ✅ Response Success ✅ -------------------
    ✔︎ [200] http://test-dev.travel-wallet.com/api/payment/v1.0/groups/724/status
    ✔︎ API: /api/payment/v1.0/groups/724/status
	✔︎ Response Header: 
		Referrer-Policy: strict-origin-when-cross-origin
		Vary: Accept, Origin
		Content-Encoding: gzip
		X-Request-Id: 494e4508-a980-4ccd-8291-e8fe5e460aa7
		Set-Cookie: __profilin=p%3Dt; path=/; HttpOnly; SameSite=Lax
		X-MiniProfiler-Original-Cache-Control: max-age=0, private, must-revalidate
		Date: Mon, 03 Jun 2024 08:18:26 GMT
		Connection: keep-alive
		X-Frame-Options: SAMEORIGIN
		Cache-Control: no-store, must-revalidate, private, max-age=0
		X-Download-Options: noopen
		X-Permitted-Cross-Domain-Policies: none
		Content-Type: application/json; charset=utf-8
		X-Runtime: 0.164296
		X-Content-Type-Options: nosniff
		Transfer-Encoding: Identity
		Status: 200 OK
		X-XSS-Protection: 1; mode=block
		X-MiniProfiler-Ids: gkapgu1u82vrkwzxed8i,vs33x8vy6mvnz116thry,khrdqdp1r452018xp3v7,5wg53bm09kh7i5o8brsy,ev8g7rwpwy3kex77xkc9,5zwr1it2lycl0vntosfk,npdmig8r0gw092wqqm6c,132yxysl3if2c32dqq9e,cieg0dg2nwuq083vt0ns,gl2mhf0jipi3q3pvn4xn,zsdolfhzhxk3b642z77h,9ny5pz8nsukubcgq1x4j,5faptivuyux6ozfn6bal,g0w8hqy9by1hln3k4nqr,kw02weci974gin1gy1x0,bo39jhoouhbriwwhy6j2,ulj8oxnwtk5kvzx7stzz,jo5yc3bjlhi672lb2yzz,cgp4ofqy5qivvxxgahit,aq5j9x7tpssji83fldj3
	✔︎ Response Data:
		{
  "code" : 2000,
  "data" : {
    "currency" : "JPY",
    "expired_at" : "2024-06-03T17:19:49.000+09:00",
    "id" : 724,
    "is_active" : true,
    "is_owner" : true,
    "max_members" : 8,
    "members" : [
      {
        "amount" : 2,
        "display_amount" : "2.0 JPY",
        "id" : 304,
        "nickname" : null,
        "profile_image_url" : null,
        "role" : "MEMBERS",
        "status" : "WAITING"
      },
      {
        "amount" : 0,
        "display_amount" : "0.0 JPY",
        "id" : 296,
        "nickname" : "박요섭",
        "profile_image_url" : null,
        "role" : "OWNER",
        "status" : "WAITING"
      }
    ],
    "name" : "박요섭240603",
    "status" : "PENDING"
  },
  "message" : "정상"
}



pyul-xegk-jwww-xtyn

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>compileBitcode</key>
	<false/>
	<key>destination</key>
	<string>export</string>
	<key>method</key>
	<string>app-store</string>
	<key>provisioningProfiles</key>
	<dict>
		<key>com.msds.customer</key>
		<string>app_Distribution</string>
	</dict>
	<key>signingCertificate</key>
	<string>Apple Distribution</string>
	<key>signingStyle</key>
	<string>manual</string>
	<key>stripSwiftSymbols</key>
	<true/>
	<key>teamID</key>
	<string>xxxxxxxxxx</string>
	<key>thinning</key>
	<string>&lt;none&gt;</string>
</dict>
</plist>


원화 이용 약관 동의가 필요합니다.
    서비스 이용을 위해 약관 동의가 필요합니다.
    리뷰 작성을 위해 약관 동의가 필요합니다.
    소셜페이 이용 시 약관 동의가 필요합니다.

private static var formatter: DateComponentsFormatter = {
        let formatter = DateComponentsFormatter()
        formatter.unitsStyle = .positional
        formatter.allowedUnits = [ .hour, .minute, .second ]
        formatter.zeroFormattingBehavior = [ .pad ]
        formatter.allowsFractionalUnits = true
        return formatter
    }()

class Stopwatch {
    private var startTime: Date?
    private var accumulatedTime:TimeInterval = 0
    func start() -> Void {
        self.startTime = Date()
    }
    func stop() -> Void {
        self.accumulatedTime = self.elapsedTime()
        self.startTime = nil
    }
    func reset() -> Void {
        self.accumulatedTime = 0
        self.startTime = nil
    }
    func elapsedTime() -> TimeInterval {
        return -(self.startTime?.timeIntervalSinceNow ??     0)+self.accumulatedTime
    }
}

•

원화 이용 약관 동의가 필요합니다.
    서비스 이용을 위해 약관 동의가 필요합니다.
    리뷰 작성을 위해 약관 동의가 필요합니다.
    소셜페이 이용 시 약관 동의가 필요합니다.

private static var formatter: DateComponentsFormatter = {
        let formatter = DateComponentsFormatter()
        formatter.unitsStyle = .positional
        formatter.allowedUnits = [ .hour, .minute, .second ]
        formatter.zeroFormattingBehavior = [ .pad ]
        formatter.allowsFractionalUnits = true
        return formatter
    }()

class Stopwatch {
    private var startTime: Date?
    private var accumulatedTime:TimeInterval = 0
    func start() -> Void {
        self.startTime = Date()
    }
    func stop() -> Void {
        self.accumulatedTime = self.elapsedTime()
        self.startTime = nil
    }
    func reset() -> Void {
        self.accumulatedTime = 0
        self.startTime = nil
    }
    func elapsedTime() -> TimeInterval {
        return -(self.startTime?.timeIntervalSinceNow ??     0)+self.accumulatedTime
    }
}

•


원화 이용 약관 동의가 필요합니다.
    서비스 이용을 위해 약관 동의가 필요합니다.
    리뷰 작성을 위해 약관 동의가 필요합니다.
    소셜페이 이용 시 약관 동의가 필요합니다.

private static var formatter: DateComponentsFormatter = {
        let formatter = DateComponentsFormatter()
        formatter.unitsStyle = .positional
        formatter.allowedUnits = [ .hour, .minute, .second ]
        formatter.zeroFormattingBehavior = [ .pad ]
        formatter.allowsFractionalUnits = true
        return formatter
    }()

class Stopwatch {
    private var startTime: Date?
    private var accumulatedTime:TimeInterval = 0
    func start() -> Void {
        self.startTime = Date()
    }
    func stop() -> Void {
        self.accumulatedTime = self.elapsedTime()
        self.startTime = nil
    }
    func reset() -> Void {
        self.accumulatedTime = 0
        self.startTime = nil
    }
    func elapsedTime() -> TimeInterval {
        return -(self.startTime?.timeIntervalSinceNow ??     0)+self.accumulatedTime
    }
}

개인(신용)정보 제3자 제공 동의
https://www.travel-wallet.com/docs/personal_info_age
금융거래정보 제3자 제공 동의
https://www.travel-wallet.com/docs/financial_information_agr
자동충전 신청 및 출금 동의서
https://www.travel-wallet.com/docs/automatic_charging_agr
자동충전 유의사항
https://www.travel-wallet.com/docs/automatic_guide


```