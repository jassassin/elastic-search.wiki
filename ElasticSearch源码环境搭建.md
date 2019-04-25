## 环境准备
* [elasticsearch v7.0.0](https://github.com/elastic/elasticsearch/tree/v7.0.0)
* [JDK12](https://www.oracle.com/technetwork/java/javase/downloads/jdk12-downloads-5295953.html)
* [IntelliJ IDEA](http://www.jetbrains.com/idea/)
## 生成idea项目文件
```
gradle idea
```
## idea本地调试
* 自定义eshome
* 拷贝elasticsearch/config、modules、pulgins到eshome目录下
* eshome/config目录下新建java.policy文件
```
grant {
    permission java.lang.RuntimePermission "createClassLoader";
};
```
* idea: run -> Edit Configurations -> + -> Application
* VM options
```
-Des.path.home=/Users/eagle/myspace/data/eshome -Des.path.conf=/Users/eagle/myspace/data/eshome/config -Xms1g -Xmx1g -Dlog4j2.disable.jmx=true -Djava.security.policy=/Users/eagle/myspace/data/eshome/config/java.policy
```
![idea](https://github.com/jassassin/elastic-search/blob/master/local-es-idea.png)
## 远程调试
* idea: run -> Edit Configurations -> + -> es-remote
* elasticsearch/config/jvm.options添加
```
# 远程调试
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005
```
* 重启elasticsearch
* 修改es-remote/Configuration/host、port远程连接到elasticsearch

![idea](https://github.com/jassassin/elastic-search/blob/master/remote-es-idea.png)
* 运行es-remote输出如下内容
```
Connected to the target VM, address: 'my-test:5005', transport: 'socket'
```