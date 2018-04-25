LogBlock is based on [logback](https://logback.qos.ch/) package.  
We will use `logback.xml` for configuration. But you can use any other way of configuring, supported by logback (see [Logback configuration](https://logback.qos.ch/manual/configuration.html))  
## Basic config
As described in [quick start guide](https://github.com/SIDSSIDS/block-logger/wiki/Quick-start-guide#choose-encoder), you should specify one of the provided encoders:
* com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder
* com.github.sidssids.blocklogger.encoder.CollapsibleBlockloggerPatternLayoutEncoder
```xml
<encoder class="com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder" />
```
The difference between them is described here [ЮЮЮ]
## Encoder settings
Each encoder extends default [PatternLayoutEncoder](https://logback.qos.ch/manual/encoders.html#PatternLayoutEncoder), so you can use any its configuration.
There are two extra properties:
* `profiling` - is a boolean value, used to enable\disable profiling information, attached to the closing block message.  
Default value: `true`
* `tabString` - is a String value, represents an indent within the block.  
Default value: '`    `' (4 spaces)

Configuration example:
```xml
<encoder class="com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder">
    <pattern>%d [%-10thread] %-5level %msg%n</pattern>
    <profiling>false</profiling>
    <tabString>....</tabString>
</encoder>
```
Output:
```
2018-04-25 18:43:06,780 [main      ] INFO  [+] block: Started...
2018-04-25 18:43:06,787 [main      ] INFO  ....inside the block
2018-04-25 18:43:06,790 [main      ] INFO  [-] block
2018-04-25 18:43:06,790 [main      ] INFO  outside the block
```