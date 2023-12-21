```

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