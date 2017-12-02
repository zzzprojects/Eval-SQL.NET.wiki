# Documentation moved [here](http://eval-sql.net/tutorials)

## Contents
- Disposing
- Looping

## Disposing
Eval SQL.NET have his own **garbage collector**, but sometime when using very large object you should dispose it yourself.

```csharp
DECLARE @bigString VARCHAR(MAX) = '... string with over 100 MB of data...'

-- AutoDispose
SET @bigString = SQLNET::New('s + "z"')
                        .ValueString('s', @bigString)
                        .AutoDispose()
                        .EvalString()

-- Manual Dispose
DECLARE @sqlnet SQLNET = SQLNET::New('s + "z"').ValueString('s', @bigString)
SET @bigString = @sqlnet.EvalString()
DECLARE @isDisposed SQL_VARIANT = @sqlnet.Dispose()
```

## Looping
Whenever you can, you should re-use an existing SQLNET object.

**Good**
- One SQLNET object is created & cache
- One delegate is cached
```sql
DECLARE @I INT = 0
DECLARE @sqlnet SQLNET = SQLNET::New('i + 1')

WHILE @I < 30000
    BEGIN
        SET @I = @sqlnet.Val('i', @I).EvalInt()
    END
```

**Bad**
- 30,000 SQLNET object is created & cached
- One delegate is cached
```
DECLARE @I INT = 0

WHILE @I < 30000
    BEGIN
        SET @I = SQLNET::New('i + 1').Val('i', @I).EvalInt()
    END
```