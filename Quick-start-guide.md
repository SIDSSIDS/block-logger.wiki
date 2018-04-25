To use Block-logger in your project you need to perform these simple steps
* [Get the source code](#getting-source-code)
* [Add a dependency](#adding-a-dependency)
* [Choose an encoder](#choose-encoder)
* [Enjoy](#enjoy)

### Getting source code
Clone block-logger repository and install maven artifact to your local maven repository:
```bash
$ git clone https://github.com/SIDSSIDS/block-logger.git
$ cd block-logger
$ mvn clean install
```
### Adding a dependency
Add a dependency to you `pom.xml` file:
```xml
<dependency>
    <groupId>com.github.sidssids</groupId>
    <artifactId>block-logger</artifactId>
    <version>0.1</version>
</dependency>
```
### Choose encoder
Use one of the encoders in your logback configuration:
* com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder
* com.github.sidssids.blocklogger.encoder.CollapsibleBlockloggerPatternLayoutEncoder

This is how your `logback.xml` file looks like, if you want to print output to console (for details see [logback manual](https://logback.qos.ch/manual/index.html)):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="com.github.sidssids.blocklogger.encoder.CollapsibleBlockloggerPatternLayoutEncoder">
            <pattern>%d [%-10thread] %-5level %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Root Logger -->
    <root level="TRACE">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```
### Enjoy
Now you can use `LogBlock` in you code in couple with standard `org.slf4j.Logger`:
```java
public static void main(String[] args) {
    Logger logger = LoggerFactory.getLogger(Main.class);        // slf4 logger

    logger.info("outside block");

    try (LogBlock log = LogBlock.info(Main.class, "block")) {   // start block
        logger.info("inside block");                            // use slf4 logger inside the block
    }                                                           // LogBlock is autoclosable
}
```
Will give you the output:
```
2018-04-25 13:04:54,631 [main      ] INFO  outside block
2018-04-25 13:04:54,682 [main      ] INFO  [+] block: Started...
2018-04-25 13:04:54,682 [main      ] INFO      inside block
2018-04-25 13:04:54,686 [main      ] INFO  [-] block
```

To get more informaion, see [[Usage]]