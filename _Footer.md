```

/* Camera 권한 체크 */
- (void)checkCameraPermission {
    AVAuthorizationStatus permission = [AVCaptureDevice authorizationStatusForMediaType:AVMediaTypeVideo];
    switch (permission) {
        case AVAuthorizationStatusAuthorized: {
            dispatch_async(dispatch_get_main_queue(), ^{
                [self loadWebView];
            });
            break;
        }
        case AVAuthorizationStatusDenied: {
            UIAlertController *alert = [UIAlertController alertControllerWithTitle:@"카메라 권한 필요"
                                                                           message:@"설정 > 개인 정보 보호 > 카메라에서 권한을 변경하실 수 있습니다."
                                                                    preferredStyle:UIAlertControllerStyleAlert];
            UIAlertAction *okAction = [UIAlertAction actionWithTitle:@"OK" style:UIAlertActionStyleDefault handler:nil];
            [alert addAction:okAction];
            [self presentViewController:alert animated:NO completion:nil];
            break;
        }
        case AVAuthorizationStatusNotDetermined: {
            // 권한 요청
            [AVCaptureDevice requestAccessForMediaType:AVMediaTypeVideo completionHandler:^(BOOL granted) {
                if (granted) {
                    dispatch_async(dispatch_get_main_queue(), ^{
                        [self loadWebView];
                    });
                } else {
                    NSLog(@"권한이 거부되었습니다.");
                    [self.navigationController popViewControllerAnimated:YES];
                }
            }];
            break;
        }
        default:
            NSLog(@"Permission = %ld", permission);
            break;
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