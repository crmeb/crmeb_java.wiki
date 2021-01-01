# WEB PC 管理端 运行和打包
## 运行以下命令之前请确认npm环境正确运行
1. 如果开发可以使用webStorem或者Vscode 
2. 终端使用自己趁手的命令行工具
3. cd 到clone项目的admin文件夹目录
4. ![](../images/screenshot_1597892271529.png)
5. 修改对应环境配置文件 ![](../images/screenshot_1597892472288.png)
6. 根据自己打包的环境配置Java Api项目请求域名
7. ![](../images/screenshot_1597892557867.png)
8. 执行安装所需包文件 npm install 
9. 打包命令可根据自身需求修改![](images/screenshot_1597892781915.png)
10. 执行 npm run build:prod   线上环境              build:prod 线上环境   
11. 打包完成之后在 admin下找到 dist目录，把dist目录下的文件夹以及文件上传到 服务器对应的站点目录即可 【此处不包含dist文件夹，是dist文件夹下面的文件】