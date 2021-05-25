# 1.log与springboot
## 1. spring-boot高版本(已知1.5.6以上)都不再支持log4j,而是支持log4j2，log4j2使用xml配置，log4j使用properties可以在properties中使用变量。
## 2. 使用log1
参考:https://my.oschina.net/duo8523/blog/1535685
首先，大家都知道的，去掉自带的logging依赖：
```xml
<dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
        <exclusions>
          <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
          </exclusion>
        </exclusions>
</dependency>
```
第二步，去掉配置的spring-boot-log4j所有依赖， spring boot 1.5.6.RELEASE版本只有spring-boot-log4j2，没有spring-boot-log4j，配置了也没用， 所以我是直接注掉下面这一段，
```xml
<dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-log4j</artifactId>
</dependency>
```
去掉了spring-boot-start-logging，高版本spring-boot也没有log4j，那我们就自己加上，需要添加log4j和commons-logging包，没有commons-logging会报错：
看报错，很明显是缺少commons-logging，那我们就给加上
```xml
<dependency>
        <groupId>commons-logging</groupId>
        <artifactId>commons-logging</artifactId>
        <version>1.2</version>
</dependency>
<dependency>
        <groupId>log4j</groupId>
        <artifactId>log4j</artifactId>
        <version>1.2.17</version>
</dependency>
```
配置文件resources/log4j.properties
```properties
log4j.rootLogger = DEBUG,tcp
log4j.appender.tcp=org.apache.log4j.net.SocketAppender
log4j.appender.tcp.Port=3456
log4j.appender.tcp.RemoteHost=127.0.0.1
log4j.appender.tcp.ReconnectionDelay=10000
log4j.appender.tcp.Application=ssmm
```
使用

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
@RestController
public class TestController {
    @RequestMapping(value = "/whe")
    public String why(){
        Logger logger=LoggerFactory.getLogger(getClass());
        logger.warn("springcloud-test-1 info:Test ELK!!!!!");
        logger.error("ytest???2021");
        return "?？";
    }
}
```
能够成功发到elk
# 2.elk与log
3)logstash.conf。文件内容如下：
```yml
input { 
  log4j {
    host => "0.0.0.0"
    port => 3456
    type => "log4j"
  }
}
output {
  elasticsearch { hosts => ["127.0.0.1"] }
}
```
4)$PWD是当前目录的意思。  
sudo docker run  -d -v "$PWD":/config-dir -p 3456:3456 logstash:2.3.3 logstash -f /config-dir/logstash.conf
使用1中的方法即可发送日志到elk