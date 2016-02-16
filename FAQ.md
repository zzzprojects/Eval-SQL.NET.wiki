## Frequently Asked Questions
 - Bug Fixing
 - Namespace
 - Performance
 - Security
 - SQL Injection

## Bug Fixing
You find a bug when compiling? Report it and it will be fixed usually within one business day.

## Namespace
All namespace support by SQL CLR are supported by Eval SQL.NET.

[Supported .NET Framework Libraries](https://msdn.microsoft.com/en-us/library/ms403279.aspx)
- CustomMarshalers
- Microsoft.VisualBasic
- Microsoft.VisualC
- mscorlib
- System
- System.Configuration
- System.Data
- System.Data.OracleClient
- System.Data.SqlXml
- System.Deployment
- System.Security
- System.Transactions
- System.Web.Services
- System.Xml
- System.Core.dll
- System.Xml.Linq.dll

All common namespace and extensions method can be used without specifying the fullname.

You can see the full list [here](https://github.com/zzzprojects/Eval-SQL.NET/blob/master/src/Z.Expressions.SqlServer.Eval/EvalContext/EvalContext.RegisterDefaultAlias.cs)

Let us know if you believe we have missing some.

## Performance
You are worried about performance? Don’t worry, Eval SQL is super-fast and can evaluate over 125,000 expressions in a loop under one second and over 500,000 using a table!

Eval SQL.NET is obviously slower then T-SQL Function but become soon faster as the complexity increase.

Keep in mind that both function and Eval SQL.NET should never be used over PURE SQL with large data.

```sql
DECLARE @startTime DATETIME,
@endTime DATETIME

DECLARE @I INT = -1
DECLARE @sqlnet SQLNET = SQLNET::New('i + 1')
-- LET Compile the expression to check the compiled performance
SET @I = @sqlnet.Val('i', @I).EvalInt()

SET @startTime = GETDATE()

WHILE @I < 125000
    BEGIN
        SET @I = @sqlnet.ValueInt('i', @I).EvalInt()
    END

SET @endTime = GETDATE()
PRINT 'StartTime = ' + CONVERT(VARCHAR(30), @startTime, 121)
PRINT 'EndTime = ' + CONVERT(VARCHAR(30), @endTime, 121)
PRINT 'Duration = ' + CONVERT(VARCHAR(30), @endTime - @starttime, 114)
```

## Security
SQL CLR allow three type of permission:
- SAFE
- EXTERNAL_ACCESS
- UNSAFE
Eval SQL.NET support all types and is installed by default with SAFE permissions.
Read more about **[SQL CLR Permissions](https://msdn.microsoft.com/en-CA/library/ms345101.aspx)**

## SQL Injection
This library allow to use parameter, so no SQL Injection is possible!

However if you build the string to evaluate as you build a dynamic SQL, then there is nothing we can do for you.