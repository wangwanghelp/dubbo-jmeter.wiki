jmeter界面如下图，请求参数支持json和groovy两种录入方式。
![](https://github.com/wangwanghelp/image/blob/master/dubbo-jmeter/15DBA096-8F6A-439A-8FCD-98A52B7A458D.png)

使用方法：
1.下载源码后执行mvn install，然后在target目录找到ApacheJMeter_dubbo_jmeter.jar放入${JMETER_HOME}/lib/ext/下
2.执行mvn dependency:copy-dependencies，然后把target/dependency中所有jar拷贝到${JMETER_HOME}/lib下
3.把需要测试的facade.jar和相关依赖jar放入到${JMETER_HOME}/lib下
4.启动jmeter增加一个java request，按照上图选择类名称及设置对应参数。然后增加一个查看结果树，每次运行能看到提示，远程输出以json格式打印到结果树中
5.如有疑问，请联系QQ:896538745
