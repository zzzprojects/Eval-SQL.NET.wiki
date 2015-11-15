## Eval
Evaluate the code or expression and return the result.

- _Eval_
- _EvalBigInt_
- _EvalBit_
- _EvalInt_
- _EvalSmallInt_
- _EvalString_
- _EvalTinyInt_

```sql
DECLARE @sqlnet SQLNET = SQLNET::New('X+Y').Val('X', 1).Val('Y', 2);

DECLARE @variant SQL_VARIANT = @sqlnet.Eval();
DECLARE @int INT = @sqlnet.EvalInt();
```

> To work with REAL type, use Eval method and cast/convert the result

## EvalSQLNET
Evaluate the code or expression and return a new SQLNET object with the result in the parameter name "value"

```sql
/* Eval and create a new SQLNET object  */
DECLARE @sqlnet SQLNET = SQLNET::New().SetCode('var list = new List<int>() { 1, 2, 3, 4}')
DECLARE @result SQLNET = @sqlnet.EvalSQLNET()

/* Re-use the value previously resolved in another expressions */
SELECT @result.SetCode('value.Count').Eval()
```

> This can be VERY useful to optimize the code with REGEX or other object you need to initalize

## EXEC SQLNET_EvalResultSet
Stored Procedures that evaluate code or expression and return a Result Set.

```sql
/* SELECT * FROM [desktop files] ORDER BY path */
DECLARE @sqlnet SQLNET = SQLNET::New().SetImpersonate(1).SetCode('
var path = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
var dir = new DirectoryInfo(path);
var files = dir.GetFiles("*.*");
return files.Select(x => x.FullName).OrderBy(x => x).ToList();
')

/* OUTPUT to client */
EXEC SQLNET_EvalResultSet @sqlnet

/* OUTPUT in a table variable */
DECLARE @files TABLE ( path VARCHAR(255) )
INSERT  INTO @files
        EXEC SQLNET_EvalResultSet @sqlnet
```
> You can output the result to the client or insert it in a table like a normal procedure with a SELECT statement.

[getting_started]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Home
[eval]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Eval
[value]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Value
[options_instance]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Instance
[options_global]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Global
[pro_license]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/PRO-License
[website]: http://eval-sql.net/