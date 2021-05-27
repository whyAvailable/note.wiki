[toc]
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
4)
使用1中的方法即可发送日志到elk
## 使用log4j2
1)logstash.conf
```yml
input { 
 # 添加tcp。可以去掉log4j
  log4j {
    mode => "server"
    host => "0.0.0.0"
    port => 3456
    type => "log4j"
  }
    tcp {  
        port => 4567
        codec => json
	type =>"log4j2"
    }  
}
output {
elasticsearch { hosts => ["127.0.0.1"] }
}
```
2）与springboot
pom
```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
                        <exclusions>
                            <exclusion>
                                <groupId>org.springframework.boot</groupId>
                                <artifactId>spring-boot-starter-logging</artifactId>
                            </exclusion>
                        </exclusions>
        </dependency>
        <!-- 引入log4j2依赖 -->
                <dependency>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-log4j2</artifactId>
                </dependency>
```
resources/log4j2-spring.xml
简单配置。文件命名为log4j2-spring时不用到application指定文件
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--Configuration后面的status，这个用于设置log4j2自身内部的信息输出，可以不设置，当设置成trace时，你会看到log4j2内部各种详细输出-->
<!--monitorInterval：Log4j能够自动检测修改配置 文件和重新配置本身，设置间隔秒数-->
<Configuration>
    <Properties>
        <!-- 格式化输出：%date表示日期，%thread表示线程名，%-5level：级别从左显示5个字符宽度 %msg：日志消息，%n是换行符-->
        <!-- %logger{36} 表示 Logger 名字最长36个字符 -->
        <property name="LOG_PATTERN" value="%date{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n" />

    </Properties>
    <Appenders>
        <Socket name="Socket" host="localhost" port="4567">
            <JsonLayout compact="true" eventEol="true" />
        </Socket>
        <console name="Console" target="SYSTEM_OUT">
            <!--输出日志的格式-->
            <PatternLayout pattern="${LOG_PATTERN}"/>
            <!--控制台只输出level及其以上级别的信息（onMatch），其他的直接拒绝（onMismatch）-->
            <ThresholdFilter level="info" onMatch="ACCEPT" onMismatch="DENY"/>
        </console>
    </Appenders>
    <Loggers>
        <Root level="info">
            <appender-ref ref="Console"/>
            <AppenderRef ref="Socket"/>
        </Root>
    </Loggers>
</Configuration>
```