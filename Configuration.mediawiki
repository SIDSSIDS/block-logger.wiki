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
Default value: `true`
* `appendParams` - is a boolean value, used to enable\disable params information, attached to the starting block message.
Default value: `true`
* `appendResult` - is a boolean value, used to enable\disable report information, attached to the closing block message.
Default value: `true`
* `appendExceptionInfo` - is a boolean value, used to enable\disable exception information, attached to the closing block message.
Default value: `true`
* `appendStackTrace` - is a boolean value, used to enable\disable exception stack trace after the closing block message.
Default value: `true`
* `tabString` - is a String value, represents an indent within the block.  
Default value: '`    `' (4 spaces)

Configuration example:
```xml
<encoder class="com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder">
    <pattern>%d [%-10thread] %-5level %msg%n</pattern>
    <profiling>true</profiling>
    <appendParams>true</appendParams>
    <appendResult>true</appendResult>
    <appendExceptionInfo>false</appendExceptionInfo>
    <appendStackTrace>false</appendStackTrace>
</encoder>
```

## Global settings
