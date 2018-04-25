Table of Contents
-----------------
* [Basic configuration](#basic-configuration)
* [Encoder settings](#encoder-settings)
* [Difference between encoders](#difference-between-encoders)


LogBlock is based on [logback](https://logback.qos.ch/) package.  
We will use `logback.xml` for configuration. But you can use any other way of configuring, supported by logback (see [Logback configuration](https://logback.qos.ch/manual/configuration.html))  
## Basic configuration
As described in [quick start guide](https://github.com/SIDSSIDS/block-logger/wiki/Quick-start-guide#choose-encoder), you should specify one of the provided encoders:
* com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder
* com.github.sidssids.blocklogger.encoder.CollapsibleBlockloggerPatternLayoutEncoder
```xml
<encoder class="com.github.sidssids.blocklogger.encoder.BlockloggerPatternLayoutEncoder" />
```
The difference between them is described [here](#difference-between-encoders).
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
## Difference between encoders
There are two encoders `BlockloggerPatternLayoutEncoder` and `CollapsibleBlockloggerPatternLayoutEncoder`. The general difference is that the second encoder will collapse empty blocks
```
2018-04-25 19:50:00,299 [main      ] INFO  [+] block: Started...
2018-04-25 19:50:00,310 [main      ] INFO  [-] block (PT-0.011S)
```
into one line without `[+]` or `[-]`
```
2018-04-25 19:50:00,310 [main      ] INFO  block (PT-0.011S)
```
This feature has some advantages and disadvantages.  

Advantages:
* empty blocks take only one line in the logs, this can save some disk space, especially if log files are huge.
* skip() method can be invoked, and the empty block won't be logged at all.

Disadvantages:
* The timestamp of a start block message will be equal to the timestamp of the first message withing the block (for collapsed blocks, the timestamp is equal to the close block message timestamp).  
This is done because of nature of collapsing. You should get a next message after the block starts to decide whether to print `collapsed block` or `opened block`.

Let's see how it works. Consider the code below:
```java
        Logger logger = LoggerFactory.getLogger(Main.class);
        logger.info("before block");
        try (LogBlock log = LogBlock.info(Main.class, "block")) {
            TimeUnit.SECONDS.sleep(1);
            logger.info("after sleep");
        }
        logger.info("after block");
```
There is an empty block with 1 second delay inside. And two messages just before and right after the block open and closed.  
If we use `BlockloggerPatternLayoutEncoder` encoder, we get the following output:
```
2018-04-25 20:21:34,854 [main      ] INFO  before block
2018-04-25 20:21:34,854 [main      ] INFO  [+] block: Started...
2018-04-25 20:21:35,854 [main      ] INFO      after sleep
2018-04-25 20:21:35,854 [main      ] INFO  [-] block (PT-1.000S)
2018-04-25 20:21:35,854 [main      ] INFO  after block
```
Look's ok. The start block message timestamp is equal to the real start of the block, but if we switch to `CollapsibleBlockloggerPatternLayoutEncoder` encoder, the output become:
```
2018-04-25 20:19:58,160 [main      ] INFO  before block
2018-04-25 20:19:59,160 [main      ] INFO  [+] block: Started...
2018-04-25 20:19:59,160 [main      ] INFO      after sleep
2018-04-25 20:19:59,160 [main      ] INFO  [-] block (PT-1.000S)
2018-04-25 20:19:59,160 [main      ] INFO  after block
```
The timestamp of the start block message equal to the timestamp of the first message inside the block.