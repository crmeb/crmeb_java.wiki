```

#!/bin/bash

#jar包文件路径及名称（目录按照各自配置）
APP_NAME=/www/wwwroot/api.java.crmeb.net/Crmeb.jar

#日志文件路径及名称（目录按照各自配置）
LOG_FILE=/www/wwwroot/api.java.crmeb.net/crmeb_out.log

#启动环境   # 如果需要配置数据和redis，请在 application-prod.yml中修改, 用jar命令修改即可
APP_YML=--spring.profiles.active=prod

#数据库配置


echo "开始停止 Crmeb 项目进程"
#查询进程，并杀掉当前jar/java程序

pid=`ps -ef|grep $APP_NAME | grep -v grep | awk '{print $2}'`
if [ $pid ];then
  echo "pid: $pid"
  kill -9 $pid
  echo "Crmeb 项目进程进程终止成功"
fi

sleep 2

#判断jar包文件是否存在，如果存在启动jar包，并时时查看启动日志

if test -e $APP_NAME;then
  echo '文件存在,开始启动此程序...'

# 启动jar包，指向日志文件，2>&1 & 表示打开或指向同一个日志文件  --spring.profiles.active=prod 启动 prod环境


  nohup java -jar $APP_NAME $APP_YML  > crmeb_out.log 2>&1 &
  echo "如果看到 Started CrmebApplication in xx seconds (JVM running for xx)说明启动成功！"

#实时查看启动日志
  tail -f $LOG_FILE


else
  echo '$APP_NAME 文件不存在,请检查。'
fi

#在 $APP_NAME 同级目录下运行  ./start.sh 命令即可启动项目。

```