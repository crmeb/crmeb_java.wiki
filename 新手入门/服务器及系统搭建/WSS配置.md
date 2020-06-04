# WSS配置

## 说明

WS协议和WSS协议两个均是WebSocket协议的SCHEM，两者一个是非安全的，一个是安全的  
HTTPS访问得时候无法使用WS协议,HTTP访问得时候不能使用WSS协议,两者不可兼得

## WSS 配置

1 进入CRMEB-PRO 后台 设置->系统设置如下图所示  
![](https://img.kancloud.cn/e1/c3/e1c394c2dab40aaa6cb433322b630144_1858x489.png)  
2\. 开启wss,上传ssl证书,这里以阿里云得ssl证书管理为例  
3\. 下载ssl证书,这里下载nginx得ssl证书,用户需要根据实际情况进行下载相应得ssl证书  
![](https://img.kancloud.cn/d4/47/d447b2f79e0b5b35239c2ac5bc386d78_1920x903.png)  
4\. 上传证书后点击提交  
5\. 从其长连接服务 php think workerman start --d  
6\. 使用https访问查看客服是否能连接成功

### 如果使用http访问,必须要关闭wss然后重启workerman