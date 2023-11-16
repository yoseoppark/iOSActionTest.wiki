func getCellTypeTitle() -> String {
            switch self {
            case .payment, .purchaseOfGoods:
                return "결제"
            case .atmWithdrawal:
                return "ATM 출금"
            case .balanceInquiry:
                return "ATM 잔고 조회"
            case .nPayment:
                return "N빵 결제"
            case .cancel:
                return "결제취소"
            case .nCancel:
                return "N빵 결제 취소"
            case .charge:
                return "충전"
            case .refund:
                return "환불"
            case .collect:
                return ""
            case .adjust:
                return "기타정산"
            case .event:
                return "이벤트충전"
            case .clearing, .minus, .manual, .dispute, .terminate:
                return "기타정산"
            case .exchangeFrom, .exchangeTo:
                return "외화간 환전"
            case .giftFrom, .giftTo:
                return "친구간 송금"
            }
        }
        
        var usageType: String {
            switch self {
            case .payment, .purchaseOfGoods:
                return "결제 승인"
            case .cancel:
                return "취소"
            case .atmWithdrawal:
                return "ATM 출금"
            case .balanceInquiry:
                return "ATM 잔고 조회"
            default:
                return ""
            }
        }
        
        var remark: String {
            switch self {
            case .event:
                return "이벤트로 지급된 외화입니다."
            case .dispute:
                return "이의 신청으로 취소된 결제 내역입니다."
            case .manual, .minus:
                return "잔액 조정을 위해 임의 지급 / 차감된 외화입니다."
            case .terminate:
                return "모바일카드 해지 과정에서 환불 불가능한 잔여 선불 충전금이 소멸된 내역입니다."
            default:
                return ""
            }
        }
        
        var transactionType: String {
            switch self {
            case .payment, .cancel, .purchaseOfGoods:
                return "체크 승인"
            case .atmWithdrawal, .balanceInquiry:
                return "승인"
            default:
                return ""
            }
        }