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

DECLARE @value_variant SQL_VARIANT = @sqlnet.Eval();
DECLARE @value_int INT = @sqlnet.EvalInt();
DECLARE @value_decimal DECIMAL(18, 2) = CAST(@sqlnet.Eval() AS DECIMAL(18, 2))

SELECT @value_variant, @value_int, @value_decimal
```

## EvalSQLNET
Evaluate the code or expression and return a new SQLNET object with the result in the parameter name "value"

```sql
/* Eval and create a new SQLNET object  */
DECLARE @sqlnet SQLNET = SQLNET::New('var list = new List<int>() { 1, 2, 3, 4}')
DECLARE @result SQLNET = @sqlnet.EvalSQLNET()

/* Use value resolved from a previous expression */
SELECT @result.Code('value.Count').Eval()
```

> Useful to optimize code with object initialization like Regex.

## EXEC SQLNET_EvalResultSet
Stored Procedures that evaluate code or expression and return a Result Set.

```sql
CREATE PROCEDURE [dbo].[select_directiry_files] @PATH VARCHAR(255)
AS
BEGIN
    DECLARE @sqlnet SQLNET = SQLNET::New('
    var dir = new DirectoryInfo(PATH);
    return dir.GetFiles("*.*").Select(x => x.FullName).OrderBy(x => x).ToList();')
    .Val('PATH', @PATH)

	/* OUTPUT to client */
	EXEC SQLNET_EvalResultSet @sqlnet

	/* OUTPUT in a table variable */
	DECLARE @files TABLE ( path VARCHAR(255) )
	INSERT  INTO @files
			EXEC SQLNET_EvalResultSet @sqlnet
END
```
> You can output the result to the client or insert it in a table like a normal procedure.

[getting_started]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Home
[eval]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Eval
[value]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Value
[options_instance]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Instance
[options_global]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Global
[pro_license]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/PRO-License
[website]: http://eval-sql.net/