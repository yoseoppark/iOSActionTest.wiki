```
// MARK: - Welcome
struct Welcome: Codable {
    let result: String
    let reviewResult: ReviewResult

    enum CodingKeys: String, CodingKey {
        case result
        case reviewResult = "review_result"
    }
}

// MARK: - ReviewResult
struct ReviewResult: Codable {
    let ocrType: String
    let ocrResult: OcrResult
    let ocrOriginImage, ocrMaskingImage, ocrFaceImage: String
    let maskInfo: MaskInfo
    let ssaMode: Bool

    enum CodingKeys: String, CodingKey {
        case ocrType = "ocr_type"
        case ocrResult = "ocr_result"
        case ocrOriginImage = "ocr_origin_image"
        case ocrMaskingImage = "ocr_masking_image"
        case ocrFaceImage = "ocr_face_image"
        case maskInfo
        case ssaMode = "ssa_mode"
    }
}

// MARK: - MaskInfo
struct MaskInfo: Codable {
    let type, rectIDNumber, rectIDIssueDate: String

    enum CodingKeys: String, CodingKey {
        case type
        case rectIDNumber = "rect_id_number"
        case rectIDIssueDate = "rect_id_issue_date"
    }
}

// MARK: - OcrResult
struct OcrResult: Codable {
    let complete, resultScanType, name, jumin: String
    let issuedDate, region, overseasResident, colorPoint: String
    let foundFace, foundEye, specularRatio, startTime: String
    let endTime, maskedJumin, fdConfidence, idTruth: String
    let idTruthRetryCount: Int
    let birth: String

    enum CodingKeys: String, CodingKey {
        case complete
        case resultScanType = "result_scan_type"
        case name, jumin
        case issuedDate = "issued_date"
        case region
        case overseasResident = "overseas_resident"
        case colorPoint = "color_point"
        case foundFace = "found_face"
        case foundEye = "found_eye"
        case specularRatio = "specular_ratio"
        case startTime = "start_time"
        case endTime = "end_time"
        case maskedJumin = "masked_jumin"
        case fdConfidence = "fd_confidence"
        case idTruth = "id_truth"
        case idTruthRetryCount = "id_truth_retry_count"
        case birth
    }
}



https://thelounge.page.link/UvTx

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