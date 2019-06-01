#当项目成功导入IDEA后，修改相关配置并能成功运行时，我们使用IDEA对项目进行打包
1. 如果需要打包成war包，需要修改项目的pom.xml文件，修改如图：
![打war包](https://images.gitee.com/uploads/images/2019/0527/193244_29750eef_1200519.png "屏幕截图.png")

2. 如果需要打包成jar包，需要修改项目的pom.xml文件，修改如图：
![打jar包](https://images.gitee.com/uploads/images/2019/0527/193208_d5025622_1200519.png "屏幕截图.png")

3. 这里以打jar包为例，在IDEA中选中项目，Ctrl+Alt+Shift+S快捷键打开弹窗，点击“Artifacts”，再点击“+”，选中“JAR”，再选择“From modules with dependencies”，将会再弹出一个弹窗，然后添加SpringBoot的主程序，如图：
![打包过程](https://images.gitee.com/uploads/images/2019/0527/200242_45296230_1200519.png "屏幕截图.png")
在弹窗中，找到工程的主程序打开，如图：
![选中主程序](https://images.gitee.com/uploads/images/2019/0527/200356_c303181d_1200519.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2019/0527/203617_b30f6be3_1200519.png "屏幕截图.png")
点击OK完成。
这里如果不能进行配置，请先删除项目META-INF中的MANIFEST.MF文件，然后再次操作即可。

4. 在IDEA的右侧边栏，选中Maven Project，然后点击“Lifecycle”下的package，然后点击运行，开始打包，之后就会打包完成。
![输入图片说明](https://images.gitee.com/uploads/images/2019/0527/200721_cc9001d5_1200519.png "屏幕截图.png")
开始打包，完成之后看到  BUILD SUCCESS  信息表示打包成功！
![输入图片说明](https://images.gitee.com/uploads/images/2019/0527/200805_658558cf_1200519.png "屏幕截图.png")

4. 打包成功之后，项目工程目录结构下会多出一个target目录，打开就能看到打包成功的war包或jar包，如图：
![包](https://images.gitee.com/uploads/images/2019/0527/194149_b55cad0e_1200519.png "屏幕截图.png")

5. 完成之后，我们就可进行发包了，可以将war包放到tomcat中运行启动；可以在cmd中用命令启动jar进行发布。这里以jar包为例，启动运行命令：       
java -jar springboot_v2-0.0.1-SNAPSHOT.jar     
你也可以为其指定运行端口，命令如下：   
java -jar springboot_v2-0.0.1-SNAPSHOT.jar --server.port=8090    
具体操作如图：
![输入图片说明](https://images.gitee.com/uploads/images/2019/0527/210449_b1c18bcd_1200519.png "屏幕截图.png")


6. 如果运行启动jar包的过程中，出现如下错误：
![错误](https://images.gitee.com/uploads/images/2019/0527/201217_2f1a941e_1200519.png "屏幕截图.png")

说明打包的过程中，没有指定项目的主程序。
解决办法：修改pom.xml文件的<build>下的<plugins>，添加如下信息：
```
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
</plugin>
				    
```
