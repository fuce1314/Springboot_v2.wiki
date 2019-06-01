### 项目如何启动
1. test.sql导入数据库

![导入数据库](https://images.gitee.com/uploads/images/2019/0602/003631_fa502509_123301.png "屏幕截图.png")

2.修改数据库连接跟密码
![输入图片说明](https://images.gitee.com/uploads/images/2019/0602/004731_87cbfddf_123301.png "屏幕截图.png")

3.修改pom.xml的mysql驱动【默认为7.0版本的驱动】
![输入图片说明](https://images.gitee.com/uploads/images/2019/0602/004243_851353b5_123301.png "屏幕截图.png")

4.运行启动方法

![输入图片说明](https://images.gitee.com/uploads/images/2019/0224/234903_b1127d58_123301.png "屏幕截图.png")

5. **注意事项** 
很多人启动以后说项目图片错乱，你需要修改此地方，因为这个rootPath为后台传入前台的一个项目地址，项目里面的静态文件都是有rootPath 为前置的
![输入图片说明](https://images.gitee.com/uploads/images/2019/0224/235032_e097e81a_123301.png "屏幕截图.png")

6.运行结果 访问地址:http://localhost:8080/login
 ![输入图片说明](https://images.gitee.com/uploads/images/2019/0224/235233_c8eb0df3_123301.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2019/0224/235310_8321537f_123301.png "屏幕截图.png")