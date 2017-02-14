Welcome to the jeeshop wiki!
Home

页面历史
快速入门
下载源代码

git clone https://github.com/dubiaopei/jeeshop.git

使用maven编译并生成eclipse/idea项目结构

mvn compile -Dmaven.test.skip=true

mvn eclipse:eclipse

此步骤中，需要联网下载依赖的jar包，可能会比较慢

导入到eclipse中

在eclipse中， 依次通过import-> general-> existing projects into workspace选择jshop所在的目录，将项目导入到eclipse中

导入数据库脚本到mysql

mysql -proot -uroot < /path/to/jshop/doc/jeeshop.sql (注意修改这里的/path/to/jshop)
(如果mysql的用户名和密码不是root/root,还需要修改应用的数据库连接配置conf.properties中的数据库用户名和密码)

使用eclipse的maven插件运行项目

在jshop的pom.xml上右键->run as-> maven build... 在弹出窗口中的goals中填写"tomcat6:run",如下：
jshop maven run config

注1：如果尚未安装maven插件，则需要先进行插件安装，插件地址：http://download.eclipse.org/technology/m2e/releases

注2：再次运行时，可以通过run(或debug)中的Run Configurations(或Debug Configurations)找到jshop，双击即可再次运行

访问主页与管理页面

主页访问:http://localhost:8080/jshop

管理后台:http://localhost:8080/jshop/manage/user/login (默认用户名密码为admin/123456)

另，部署可参考：如何将项目部署到eclipse中