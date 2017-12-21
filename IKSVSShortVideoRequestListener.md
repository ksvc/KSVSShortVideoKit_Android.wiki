## onRequestDate
IKSVSShortVideoRequestListener使用泛型实现，比如在查询已上传视频时，可以new IKSVSShortVideoData.IKSVSShortVideoRequestListener<VideoInfos>()。
此时onRequestDate回调时会返回VideoInfos对象。

* 回调含义：onRequestDate 回调，代表数据加载成功
* 回调时机：调用相应的方法时，异步回调。比如调用getUploadVideos方法
* 回调线程：主线程

## onRequestFailed
* 回调含义：代表数据加载失败
* 回调时机：调用相应的方法时，异步回调。比如调用getUploadVideos方法
* 回调线程：主线程
* 出现时建议处理逻辑：
  1. 如果出现KSVS_SERVER_NOTLOGGEDIN错误时，建议检查UserToken是否验证失败
  2. 如果无网络或者网络过差，建议提示用户
  3. 如果出现鉴权相关提示，建议重新进行鉴权