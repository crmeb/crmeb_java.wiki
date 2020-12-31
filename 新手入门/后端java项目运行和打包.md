## 打包前准备工作
1. 一个主域名，3个子域名共计4个域名    
2. 主域名用于访问移动端，子域名2用于PC管理后台，子域名3用于访问Java Api，子域名4用于图片资源访问
3. 举例4个域名，下文中会用此来代替
>     1. 移动端    --->  https://www.app.com
>     2. PC 后台    --->  https://admin.app.com
>     3. Java Api    --->  https://api.app.com
>     4. 图片资源    --->  https://image.app.com

# Java项目运行和打包
>     1. 把Java项目导入idea
   2. ![](../images/screenshot_1597891760052.png)
   3. 选择项目中的 crmeb文件夹，也就是Java Api子项目 ![](../images/screenshot_1597891877566.png)
   4. 等项目自动载入完成
   5. 项目配置    根据自己的实际情况配置![](../images/screenshot_1597894150924.png)
   6. shell部署脚本配置  ![](../images/screenshot_1597894279171.png)
   7. 打包项目 ![](../images/screenshot_1597891981215.png)
   8. 开源不易，我司统计下安装量，只有首次部署会统计，不会有任何影响，请根据自己的具体情况修改下，版本号不需要修改 ![](../images/screenshot_1597894371373.png)
   12. 看见  BUILD SUCCESS  打包完成![](../images/screenshot_1597892069883.png)
