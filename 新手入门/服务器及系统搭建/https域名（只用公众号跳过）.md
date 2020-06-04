## **①使用小程序请配置ssl证书，只使用公众号 可以不用配置，跳过此步骤。**

## **②腾讯要求小程序必须为https域名，即安装SSL证书。**

## **③如已经SSL证书，可查看宝塔官方文档：[https://www.bt.cn/bbs/thread-704-1-1.html](https://www.bt.cn/bbs/thread-704-1-1.html)安装配置。**

## **④以下教程针对无SSL证书的用户使用**

#### 1.宝塔后台点击设置，弹出框内点击**SSL**

![](https://img.kancloud.cn/d4/a1/d4a12a7eb95703ac9d903c71dc6ebb73_1400x863.png)

#### 2.未登录宝塔账户，需先在宝塔官网（[点击查看](https://www.bt.cn/?invite_code=MV93aGNjY3c=)）注册帐号，并认证。**个人实名认证**即可。

![](https://img.kancloud.cn/01/5e/015edd227c6fa135a03875f069e7648c_374x148.png)  
![](https://img.kancloud.cn/99/16/9916b0b363c90f6b43f0d049439ea063_522x162.png)  
![](https://img.kancloud.cn/f9/d0/f9d023185286d22943ed861035525720_639x568.png)  
提交信息，认证即可

#### 3.返回你的宝塔面板后台。**登录**刚申请认证的帐号。

![](https://img.kancloud.cn/d4/a8/d4a8092b038c401d5c2de6f149e8205f_637x438.png)

#### 4.选择你要申请SSL证书的域名，点击申请。

![](https://img.kancloud.cn/46/f3/46f357738630d1f15b26208b7941dc4b_706x609.png)

#### 5.申请通过后，点击**部署**即可。

注：

1.此证书为宝塔免费证书，有效期一年。  
2.如一直显示“验证域名”，可以稍后再试，或者查询宝塔官方解决办法。  
3.如一直无法通过，可按照下面第6步，申请Let‘s Encrypt证书  
![](https://img.kancloud.cn/09/16/09160b540660c5e4e9dc8822a65e5373_726x532.png)  
6.一直域名验证失败怎么办？  
可以申请别的证书，一般你的域名供应商都有提供SSL证书。也可以在宝塔申请Let‘s Encrypt证书。  
注：Let‘s Encrypt证书有效期为：三个月。  
![](https://img.kancloud.cn/d7/be/d7bedc51b718714951270114516f285f_668x464.png)  
7.申请后点击保存部署即可。