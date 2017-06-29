Welcome to the HNBNetWork wiki!
## 一：目的
* 1 实现集约型和离散型的网络请求，基于AFN 研究集约型网络和离散型网络的区别
* 2 demo for mvvm
## 二：功能
 * 1 实现网络基础功能，post,delete,upload,
 * 2 网络提示，网络取消
 * 3 网络缓存
## 三：参考代码
* YTKNetWork
	* 1.1 YTKNetworkAgent : 调用afn 来请求，取消NSURLSessionTask
	* 方法 - (void)addRequest:(YTKBaseRequest *)request 
		*  使用AFHTTPSessionManager *manager dataTaskWithRequest 请求网络，并将NSURLSessionTask.taskIdentifier 记录到 _requestsRecord 字典中用来取消,记录到字典的时候使用到了锁。
	* 方法 - (void)cancelRequest:(YTKBaseRequest *)request
		* [request.requestTask cancel];
		* [self removeRequestFromRecord:request];
		* [request clearCompletionBlock];
	* 方法 - (void)cancelAllRequests
		* 取消所有请求
	* 方法 - (void)handleRequestResult:(NSURLSessionTask *)task responseObject:(id)responseObject error:(NSError *)error
		* 处理成功失败请求回调
	* 方法 - (NSString *)buildRequestUrl:(YTKBaseRequest *)request
		* 根据设置的接口stringUrl返回实际url，可做cdn等操作
	* 1.2 YTKBaseRequest 请求start stop 配置cdn,超时时间等
	* 方法 - (void)setCompletionBlockWithSuccess:(YTKRequestCompletionBlock)success
                              failure:(YTKRequestCompletionBlock)failure {
		* 给出成功失败回调接口
	* 方法 - (void)clearCompletionBlock
		* 清空成功失败回调
	* 方法 - (void)start 
		* 调用 [YTKNetworkAgent addRequest:self];
	* 方法 - (void)startWithCompletionBlockWithSuccess:(YTKRequestCompletionBlock)success
                                    failure:(YTKRequestCompletionBlock)failure
		* 同start
	* 方法 - (void)stop
		* 调用 [[YTKNetworkAgent sharedAgent] cancelRequest:self]
	* 其他方法，如设置cdn，json校验，设置请求类型，超时时间。

	* 1.3 YTKRequest 请求缓存
	* 方法 - (void)start
		* 1 检查是否忽略缓存 2 然后检查是否需要缓存 3 尝试缓存 4 缓存成功处理回调，缓存错误重新请求