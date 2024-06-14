```

case userUUIDDifferent = 1006
    case userNotExisting = 1005
    case passwordWrong5Times = 1001
    case userRemoved = 1009           //탈퇴된 계정
    case userBanned = 1011            //사용이 거부된 계정

[
    {
      "group_name" : "트래블페이",
      "records" : [
        {
          "description" : "현재 충전되어 있는 모든 통화금액의 합산입니다.\n충전금을 사용하여 여분이 생기면 다시 충전 할 수 있습니다.",
          "sub_records" : [
            {
              "current_amount" : 1634357,
              "display_current_amount" : "충전금액 1,634,357 원",
              "display_limit_amount" : "2,000,000원",
              "display_remain_amount" : "충전한도 365,643원",
              "limit_amount" : 2000000,
              "remain_amount" : 365643,
              "sub_title" : "내 카드 한도"
            }
          ],
          "title" : "카드충전한도"
        },
        {
          "description" : "ATM출금은 1회 400불까지 인출 가능합니다.",
          "sub_records" : [
            {
              "current_amount" : 0,
              "display_current_amount" : "이용금액 $ 0",
              "display_limit_amount" : "$ 1,000",
              "display_remain_amount" : "이용가능금액 $ 1,000",
              "limit_amount" : 1000,
              "remain_amount" : 1000,
              "sub_title" : "1일 한도"
            },
            {
              "current_amount" : 0,
              "display_current_amount" : "이용금액 $ 0",
              "display_limit_amount" : "$ 2,000",
              "display_remain_amount" : "이용가능금액 $ 2,000",
              "limit_amount" : 2000,
              "remain_amount" : 2000,
              "sub_title" : "월간 한도"
            }
          ],
          "title" : "ATM출금한도"
        },
        {
          "description" : "계좌송금은 1일 1회 가능합니다.",
          "sub_records" : [
            {
              "current_amount" : 0,
              "display_current_amount" : "이용금액 $ 0",
              "display_limit_amount" : "$ 10,000",
              "display_remain_amount" : "이용가능금액 $ 10,000",
              "limit_amount" : 10000,
              "remain_amount" : 10000,
              "sub_title" : "월간 한도"
            },
            {
              "current_amount" : 0,
              "display_current_amount" : "이용금액 $ 0",
              "display_limit_amount" : "$ 50,000",
              "display_remain_amount" : "이용가능금액 $ 50,000",
              "limit_amount" : 50000,
              "remain_amount" : 50000,
              "sub_title" : "연간 한도"
            }
          ],
          "title" : "계좌송금한도"
        },
        {
          "description" : "연간 카드 결제 한도 10만 달러를 초과해 결제할 수 없습니다.\n카드 결제 금액은 연간으로 집계되며, 매년 1월 1일 한국시간 기준으로 초기화됩니다.",
          "sub_records" : [
            {
              "current_amount" : 0,
              "display_current_amount" : "이용금액 $ 0",
              "display_limit_amount" : "$ 100,000",
              "display_remain_amount" : "이용가능금액 $ 100,000",
              "limit_amount" : 100000,
              "remain_amount" : 100000,
              "sub_title" : "연간 한도"
            }
          ],
          "title" : "카드결제한도"
        }
      ]
    }
  ]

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

•

```