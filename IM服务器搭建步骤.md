1，直接使用虚拟机irteam账号家目录（/home1/irteam）里的set_webapps.sh脚本，执行命令：sudo ./set_webapps.sh -jdk8 -tomcat7
	就可以一键式安装jdk，tomcat，apache
	jdk，tomcat，apache安装到/home1/irteam/apps目录
	日志目录是/home1/irteam/logs

2，调用maven命令编译oneapp-im服务器代码，在oneapp-im代码根目录执行mvn clean package war:exploded -Denv=dev -Pbdsdeploy
	-Denv=dev表示使用dev配置文件，使用src/main/filters/dev/database/mmm/00.properties目录下面的配置文件
	执行命令后会在oneapp-im代码根目录上一层创建deploy目录，所有的结果文件都会存放到deploy目录下
	

3，按照README.md文档的描述，执行安装步骤
	拷贝META-INF和WEB-INF两个文件夹到/home1/irteam/deploy/chat-im/doc_base/目录下
	拷贝ROOT.xml文件到/home1/irteam/apps/tomcat/conf/chatting/im/
	拷贝server.xml文件到/home1/irteam/apps/tomcat/conf/
	如果目标文件夹不存在就手工创建即可

4，设置环境变量
	修改/home1/irteam/.bashrc文件，添加如下部分到文件末尾
	### WEBAPPS ENV ###
	export APP_HOME=/home1/irteam
	export JAVA_HOME=${APP_HOME}/apps/jdk
	export APACHE_HTTP_HOME=${APP_HOME}/apps/apache
	export TOMCAT_HOME=${APP_HOME}/apps/tomcat
 
	# PATH
	export PATH=${JAVA_HOME}/bin:${APACHE_HTTP_HOME}/bin:${PATH}

5，执行exit命令退出终端，重新登录，执行源码目录doc/webapps.sh脚本启动IM服务器
	命令：./webapps.sh start
	停止服务器命令：./webapps.sh stop
	重启服务器命令：./webapps.sh restart

6，IM服务器java代码日志输出到tomcat服务器日志中，目录是/home1/irteam/logs/tomcat/catalina.out
	
