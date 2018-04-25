### LogBlock description
LogBlock is a core class of block-logger package. It's used to create a log block.
```
2018-04-25 15:45:31,379 [main      ] INFO  [+] authenticate (id=100, user_name=SIDSSIDS): Started...
2018-04-25 15:45:31,379 [main      ] INFO      checking password
2018-04-25 15:45:31,383 [main      ] WARN  [-] authenticate (PT-0.008S): Result - wrong password
2018-04-25 15:45:31,384 [main      ] INFO  [+] authenticate (id=100, user_name=SIDSSIDS): Started...
2018-04-25 15:45:31,384 [main      ] INFO      checking password
2018-04-25 15:45:31,384 [main      ] INFO      generating sessionId
2018-04-25 15:45:31,390 [main      ] INFO  [-] authenticate (PT-0.006S): Result - sessionId=1df8fedc-d884-4131-a9e1-77f1c0ebc17d
```
* The block is started with `[+]` followed by the __block title__ with __parameters__ `authenticate (id=100, user_name=SIDSSIDS)`.
* Any message within the body of the block will be printed with an indent.
* The block ends with `[-]` followed by the __block title__, __duration__ `(PT-0.017S)` and a __result__ `Result - sessionId=4a60a850-9948-4ac2-aa6d-1683ce859035`.
* __Duration__ is a time difference between block creation and `close()` method invocation.
* __Result__ is a optional message, giving some information about result of the block invocation.

See [[Configuration]].
### Simple case
