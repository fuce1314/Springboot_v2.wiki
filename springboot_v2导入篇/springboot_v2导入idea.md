第一步：复制项目git地址
![输入图片说明](https://images.gitee.com/uploads/images/2019/0524/142128_ab3b0d4d_1200519.png "屏幕截图.png")

第二步：导入到IDEA
1.启动IDEA编辑器，操作步骤：【File -> New -> Project from Version Control -> git】

![输入图片说明](https://images.gitee.com/uploads/images/2019/0524/142530_e3ebb75f_1200519.png "屏幕截图.png")

在弹窗URL中输入刚才复制项目的地址，如下：
![输入图片说明](https://images.gitee.com/uploads/images/2019/0524/142737_32f599c2_1200519.png "屏幕截图.png")

在本地提前创建好一个名为SpringBoot_v2的空文件夹，用来存放项目，将这个创建的空文件夹的路径复制填写到Directory中，这里以E:\code\SpringBoot\SpringBoot_v2为例。

然后点击Clone克隆项目。

2.稍等一下，
![](https://images.gitee.com/uploads/images/2019/0524/225700_148a169d_1200519.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2019/0524/225726_e85c1bb4_1200519.png "屏幕截图.png")
之后刷新pom.xml文件，完成依赖下载，项目就构建好了。如下：
![项目目录结构](https://images.gitee.com/uploads/images/2019/0524/230211_d814a2d0_1200519.png "屏幕截图.png")

3. 创建数据库，执行doc文件夹下的test.sql，然后修改application-dev.yml文件的数据库配置信息，如下：
![数据库配置信息](https://images.gitee.com/uploads/images/2019/0524/231120_7b03a6b3_1200519.png "屏幕截图.png")
然后启动项目访问即可。
![输入图片说明](https://images.gitee.com/uploads/images/2019/0524/231833_7bffa74b_1200519.png "屏幕截图.png")

4.到这里就算完成了项目的导入工作了，后续自己开发吧！