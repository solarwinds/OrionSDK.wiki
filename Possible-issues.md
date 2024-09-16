## Date/time Functions

When using `GETUTCDATE()` function, please note that you will see an incorrect time offset if your SQL Server is in a different timezone than you.

We recommend that you leverage the `GETDATE()` function first to perform any time modifications and then use the `TOUTC()` function at the end if you are in another timezone.

Examples:

`TOUTC(ADDMINUTE(-10,GETDATE()))`

`MINUTEDIFF(TOUTC(GETDATE()),Timestamp)`