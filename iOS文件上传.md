[IOS 网络请求之 AFNetWorking 3.x 使用](https://juejin.im/entry/589d1aa161ff4b006b37408e)


```
[IGHTTPRequest uploadFileWithPath:@"data/data/saveData" parameters:nil name:@"dataFile" fileName:@"logfile" mimeType:@"multipart/form-data" fileData:fileData progress:^(NSProgress *progress) {

    } result:^(IGResponseModel *responseModel, NSError *error) {
        NSLog(@"res:%@",responseModel.resHeader.code);
    }];
```

[iOS-NSURLSession上传文件](https://www.jianshu.com/p/d34783733d06)


示例代码

```
- (void)upload {
    NSString *bound = @"sjdkjfldjlkdjflkdjdfafd";
    // 1. 创建请求
    NSString *urlStr = [NSString stringWithFormat:@"https://domain.com/%@",kUploadTrackDataApi];
    NSURL *url = [NSURL URLWithString:urlStr];
    NSMutableURLRequest *request = [NSMutableURLRequest requestWithURL:url];
    
    request.HTTPMethod = @"POST";
    // 设置请求头,告诉服务器本次长传的时文件信息 // 这一块的内容是不变的!
    NSString *contentType = [NSString stringWithFormat:@"multipart/form-data; boundary=%@",bound];
    [request setValue:contentType forHTTPHeaderField:@"Content-Type"];
    
    // 设置请求体,拼接文件传输格式
    NSMutableString *bodyHeaderStr = [NSMutableString stringWithFormat:@"--%@\r\n",bound];
    [bodyHeaderStr appendFormat:@"Content-Disposition: form-data; name=%@; filename=%@\r\n",@"dataFile",@"JSON"];
    [bodyHeaderStr appendString:@"Content-Type: application/octet-stream\r\n\r\n"];//两个换行
    NSData *fileData = [NSData dataWithContentsOfFile:self.storagePath];
    NSMutableString *bodyFooterStr = [NSMutableString stringWithFormat:@"\r\n--%@--",bound];
    //拼接成二进制数据
    NSMutableData *bodyData = [NSMutableData data];
    [bodyData appendData:[bodyHeaderStr dataUsingEncoding:NSUTF8StringEncoding]];
    [bodyData appendData:fileData];
    [bodyData appendData:[bodyFooterStr dataUsingEncoding:NSUTF8StringEncoding]];
    
    //request.HTTPBody = bodyData ；
    
    // 2. 发送请求
    [[[NSURLSession sharedSession] uploadTaskWithRequest:request fromData: bodyData completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
        NSLog(@"%@",[[NSString alloc] initWithData:data encoding:NSUTF8StringEncoding]);
    }] resume];
}
```