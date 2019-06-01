1. 在导入MySQL数据库之前，需要先创建数据库，项目支持的数据库版本可以是MySQL7.0 或 MySQL8.0的。通过Navicat工具创建数据库，如下：
![输入图片说明](https://images.gitee.com/uploads/images/2019/0529/093538_9e01860b_1200519.png "屏幕截图.png")
字符集推荐使用 utf8mb4 -- UTF-8 Unicode

2. 然后导入项目的sql文件，如下：
![输入图片说明](https://images.gitee.com/uploads/images/2019/0529/093756_743f5e91_1200519.png "屏幕截图.png")

3. 记得根据自己的MySQL版本信息修改pom.xml文件中的依赖，以及修改application-dev.yml文件中对应的配置信息以及数据库名、账号、密码等。