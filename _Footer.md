목적) 서버에서 받은 공개키 하드코딩

1. 대칭키를 가지고있는가?(키체인에서 가져오기)

없다면

2. 서버에 대칭키조회 API를 호출한다

	2-1. RSA(비대칭) 키 페어 생성 (private_from_Client, Public_from_Client) > private_from_Client키를 보유

	2-2. 파라메터 생성: 'Public_from_Client'를 'Server-공개키'로 RSA암호화한값
		Server-공개키(스트링) > RSA.init(String)
		RSA.ency / RSA.decryp

	2-3. response data를 암호화된 대칭키를 private_from_Client를 사용해서 복호화한다

	2-4. 키체인에 저장한다

3. 2번에서 오류 발생시 앱 진입을 시키지 않는다 > 팝업을 띄우고 메세지는 서버에서내려준다 결정한다 > 버튼액션은 팝업 후 앱종료시키기