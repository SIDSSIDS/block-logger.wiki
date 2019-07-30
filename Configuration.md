Table of Contents
-----------------
* [Basic configuration](#basic-configuration)
* [Encoder settings](#encoder-settings)
* [Global settings](#global-settings)


LogBlock is based on [logback](https://logback.qos.ch/) package.  
We will use `logback.xml` for configuration. But you can use any other way of configuring, supported by logback (see [Logback configuration](https://logback.qos.ch/manual/configuration.html))  
## Basic configuration
As described in [quick start guide](https://github.com/SIDSSIDS/block-logger/wiki/Quick-start-guide#setup-encoder), you should specify the encoder `com.github.sidssids.blocklogger.encoder.CollapsibleBlockloggerPatternLayoutEncoder`:
```xml
<encoder class="com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder" />
```
## Encoder settings
Each encoder extends default [PatternLayoutEncoder](https://logback.qos.ch/manual/encoders.html#PatternLayoutEncoder), so you can use any its configuration.
There are extra properties:
* `profiling` - is a boolean value, used to enable\disable profiling information, attached to the closing block message.  
<br>Default value: `true`
* `appendParams` - is a boolean value, used to enable\disable params information, attached to the starting block message.
<br>Default value: `true`
* `appendResult` - is a boolean value, used to enable\disable report information, attached to the closing block message.
<br>Default value: `true`
* `appendExceptionInfo` - is a boolean value, used to enable\disable exception information, attached to the closing block message.
<br>Default value: `true`
* `appendStackTrace` - is a boolean value, used to enable\disable exception stack trace after the closing block message.
<br>Default value: `true`

Configuration example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder">
            <pattern>%d [%-10thread] %-5level %msg%n</pattern>
            <profiling>true</profiling>
            <appendParams>true</appendParams>
            <appendResult>true</appendResult>
            <appendExceptionInfo>false</appendExceptionInfo>
            <appendStackTrace>false</appendStackTrace>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>
</configuration>
```

## Global settings
There are two global settings:
* `com.github.sidssids.blocklogger.indention.enabled` - is a boolean value, used to enable\disable indentation.
<br>Default value: `true`
* `com.github.sidssids.blocklogger.indention.tabString` - is a string value, used as indent
<br>Default value: '`    `' (4 spaces)

Usage example: 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <property scope="context" name="com.github.sidssids.blocklogger.indention.enabled" value="true"/>
    <property scope="context" name="com.github.sidssids.blocklogger.indention.tabString" value="|---"/>

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder">
            <pattern>%d [%-10thread] %-5level %msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>
</configuration>
```