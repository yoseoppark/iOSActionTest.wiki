class RSAKeyEncoding: NSObject {

  // ASN.1 identifiers
  private let bitStringIdentifier: UInt8 = 0x03
  private let sequenceIdentifier: UInt8 = 0x30

  // ASN.1 AlgorithmIdentfier for RSA encryption: OID 1 2 840 113549 1 1 1 and NULL
  private let algorithmIdentifierForRSAEncryption: [UInt8] = [0x30, 0x0d, 0x06,
    0x09, 0x2a, 0x86, 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x01, 0x01, 0x05, 0x00]

  /// Converts the DER encoding of an RSA public key that is either fetched from the
  /// keychain (e.g. by using `SecItemCopyMatching(_:_:)`) or retrieved in another way
  /// (e.g. by using `SecKeyCopyExternalRepresentation(_:_:)`), to a format typically
  /// used by tools and programming languages outside the Apple ecosystem (such as
  /// OpenSSL, Java, PHP and Perl). The DER encoding of an RSA public key created by
  /// iOS is represented with the ASN.1 RSAPublicKey type as defined by PKCS #1.
  /// However, many systems outside the Apple ecosystem expect the DER encoding of a
  /// key to be represented with the ASN.1 SubjectPublicKeyInfo type as defined by
  /// X.509. The two types are related in a way that if the SubjectPublicKeyInfo’s
  /// algorithm field contains the rsaEncryption object identifier as defined by
  /// PKCS #1, the subjectPublicKey field shall contain the DER encoding of an
  /// RSAPublicKey type.
  ///
  /// - Parameter rsaPublicKeyData: A data object containing the DER encoding of an
  ///     RSA public key, which is represented with the ASN.1 RSAPublicKey type.
  /// - Returns: A data object containing the DER encoding of an RSA public key, which
  ///     is represented with the ASN.1 SubjectPublicKeyInfo type.
  func convertToX509EncodedKey(_ rsaPublicKeyData: Data) -> Data {
    var derEncodedKeyBytes = [UInt8](rsaPublicKeyData)

    // Insert ASN.1 BIT STRING bytes at the beginning of the array
    derEncodedKeyBytes.insert(0x00, at: 0)
    derEncodedKeyBytes.insert(contentsOf: lengthField(of: derEncodedKeyBytes), at: 0)
    derEncodedKeyBytes.insert(bitStringIdentifier, at: 0)

    // Insert ASN.1 AlgorithmIdentifier bytes at the beginning of the array
    derEncodedKeyBytes.insert(contentsOf: algorithmIdentifierForRSAEncryption, at: 0)

    // Insert ASN.1 SEQUENCE bytes at the beginning of the array
    derEncodedKeyBytes.insert(contentsOf: lengthField(of: derEncodedKeyBytes), at: 0)
    derEncodedKeyBytes.insert(sequenceIdentifier, at: 0)

    return Data(derEncodedKeyBytes)
  }

  private func lengthField(of valueField: [UInt8]) -> [UInt8] {
    var length = valueField.count

    if length < 128 {
      return [ UInt8(length) ]
    }

    // Number of bytes needed to encode the length
    let lengthBytesCount = Int((log2(Double(length)) / 8) + 1)

    // First byte encodes the number of remaining bytes in this field
    let firstLengthFieldByte = UInt8(128 + lengthBytesCount)

    var lengthField: [UInt8] = []
    for _ in 0..<lengthBytesCount {
      // Take the last 8 bits of length
      let lengthByte = UInt8(length & 0xff)
      // Insert them at the beginning of the array
      lengthField.insert(lengthByte, at: 0)
      // Delete the last 8 bits of length
      length = length >> 8
    }

    // Insert firstLengthFieldByte at the beginning of the array
    lengthField.insert(firstLengthFieldByte, at: 0)

    return lengthField
  }
}

MIIBCwKCAQICRs9UW1qjknVKhifxUoBmfpd31SILdamDXrF4Fps/uCAq1/AoqTns6mvX3hmG9zSXbogALIJLcAZ7YpNVGS59rvHIn4q0zT4qPGV0iJiTe5jxGxBReqRtKWmKlZYfepMPUUl4IIVrF0oGkjz+yzoqZBWcLeUENWIS935QsBEkQJjZ4gqv2nE3TiA9WDwS8rMeDq9v2ZTvyALjQm/ccw9oet56zh5a2m6YaeOkZ/gpukQVhmQmBN28DZcDzcx4zH341bkGgI2IfOYsMsuU7uJMCjJacOUz5Gc+aokBbmIDAaBJ9HOl5rFPCLsO0xCyeUyCMizialH2AizT6ZTE6mUf4hkCAwEAAQ==


var statusCode: OSStatus
        var publicKey: SecKey?
        var privateKey: SecKey?
   
        let publicKeyAttribute: [NSObject : NSObject] = [kSecAttrIsPermanent: true as NSObject, kSecAttrApplicationTag: "com.anu.keys.apppublic".data(using: String.Encoding.utf8)! as NSObject]
   
        let privateKeyAtrribute: [NSObject: NSObject] = [kSecAttrIsPermanent: true as NSObject, kSecAttrApplicationTag: "com.anu.keys.appprivate".data(using: String.Encoding.utf8)! as NSObject]
   
        var keyPairAttr = [NSObject: Any]()
        keyPairAttr[kSecAttrType] = kSecAttrKeyTypeRSA
        keyPairAttr[kSecAttrKeySizeInBits] = 2048
        keyPairAttr[kSecReturnData] = true
        keyPairAttr[kSecPublicKeyAttrs] = publicKeyAttribute
        keyPairAttr[kSecPrivateKeyAttrs] = privateKeyAtrribute
  
   
        statusCode = SecKeyGeneratePair(keyPairAttr as CFDictionary, &publicKey, &privateKey)


var error:Unmanaged<CFError>?
if let cfdata = SecKeyCopyExternalRepresentation(publicKey!, &error) {
   let data:Data = cfdata as Data
   let b64Key = data.base64EncodedString()
}

-----------

MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzi88vvDJjb/YJpC0YzQ4b5IcsHEonBLl20ZJ9q5NaZ6KO+cdhbJq6efoRQxts+q7yy/H9viZuPAtjzN9bTN8QutIpQrHd/H0haoyWVcJCS/fDT3qPUOr/7aRtRZv10YPYYdgf2qCYdsNlSUn9ksvuBORc3rJ9G5NApi3XdUshSTnBbFyp47WWmHaShg1cnGa3C5tQsqK9IzrZ9iDcPYUDbCo6kYhcM84P5bW8n3qxrpKx/LaFkDU6HjCVdgETZ09Dz0K9zytYBTji1AKPKMS2rNcinSJS3YEsRQFTa0hYHZbZ6yKU/A/4I+zxFC8cLa3YhGWlAlNZDB5Sj4vFwF65QIDAQAB

================= 클라이언트 Public Key 생성: 	MIIBCgKCAQEAmeh1yTVFzfU1vZaNVTSgzC1Oc5BJatyD3+VKL/EwRoMDoEraqfFP52F7z7C996z+FeRQXRXnw6LaTqsggbM7F0osWBnEXkiszWl/eQFdaPyzSS1VqtDCizfridAVyde4+mntiJ0C8vHcWXRxPQX/TbNp14qFIccMKlwb9kDutbJvaWDnBTw1pTlc7Amf2BVN/A7k7uNaytxNN9PFNIrdOs6fWY5NGA+z+ZrDOt5bM/btKVdz1aKt/Gg0JULuxm0Rbaw3sSEs87bvyqbyq8bDOQvAdbR5tDPh/t7hwtx2kPxpzXQVW8uOaEnQWFoidw0k6HintcS5r78WKDptbD8XawIDAQAB
================= 서버 Public Key String: 
MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEA2LYS96ZSNVKdT6DjxFJPzulasbsEQqCkvqHxmBqS7RnSIyaVQ/Jw+RXEfbYIAWKz8s11S6Df+vdGHhbtdxYC1InZ3Og5P49fjqV+2bOd02zxt6MEQ9J13E+FVZfvu1hYk9P6SNdGAYRxTSUew6WpT0IcW4tV08KpDoAyoZC88xoI1X9dG6pFzulT78a0/L+1v1zGau5ICJgi1tl0LTump2/f1doT9l9EQwcN7Y5r5u6MtiSYqAwgHzBXmY333tgZpWCnu3vIagrmqeMQ/ejzfcb4YCSzIPejNaKpjhHzQfbdL6TM5PLLPfmgb0J58/iJ6YQvwgEzBvLsTYfHgtRDWWBtHGO+QUMNtxOh1bjfMqIYeJvgnaqWIWP6y9siUHgy+XTxlpIuwbvJlYKMeixdzzMXcOLxzlE9BxA7Ku+nGm4L1R47vdaYKoTk7pVAzqjrheZHQ0ScG8EWAa9zr0NA33zb+HvQonDQynZtW1MIEIe9UWgkyY77JVBRwZj3LU7FCJEd49/lYCTAbwgsU+Pc+zAJC5HRZi5lIa/GdwuxNtRNPiZgPXwjCTUJ9cjIYIR4zgOyxkWROEtONRjTcTnQ0DKix7tICQS3N90ZK2ffMraru608LwvZlH4eF2OfBh48mGvxMQqKE5rJ5lwfj2dcpuH+IQKsqjAeZ2i8No8LHSMCAwEAAQ==
================= 서버 Public Key로 클라이언트 Public Key 암호화 시작
================= 서버 Public Key로 클라이언트 Public Key 암호화 완료: 	L35sdEUUZaNJxBvudswiAe7XKqxzNDiQbrqh8HOflwentNFItutEHz1GkOBpTNkUtEOk9v7B8nu3pg06BtJXnTOabgFv7X1Ns9sJLY4EhLhRrFXwLwOpFwOnfCj4ayNjBz/206uhVPT3otgtl8eZimFPGt+XV+MYx98V0HsIjsJ236gkRYVykxmQcLzmkknDwy9/A+fm1PIs4veNpfqP69hS0U+bi9hGq7cIJ3++wKKPbLIumvWnTrm+hMA+7jxLg+LGB65z9Xfg9pICDhCEr3VSLnb582I2o6CEwZIXinITrWE7Ftz/tUVToimsaQEdPrNg5sREL7ciWrnU9BdpYcikyxmEpQ43LE7lnOI6al9CHd8TZD84uifFg/HtnKZr4YFU9RmHeLFTxEHkq+CJ7M02mcXXm8Mta0ye8hRHr2MKrDZNfIY52CX7szcG0srKW7vw5qSBMzBFXju3m/XcypukTeHS8Q5hU+6J4sEe6WECDKdvMZyETLOU5FkkALPdmitX5Lky6TcFWzeomZ3OOCF7MLWF1YbQDux3cdMk0XMWDuWIeVBuYwqOzxJo2NyGhJ0Zk6tg8jG+253xBh4VdFsvgI7EnqfUbOg7TW7tIOEEDUTyKTMzaUUl6/Yd5iT0tUB5isEB2F78zolQ3v0USgr/8GDEhxF5WjQDa1cku80=