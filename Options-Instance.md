## AutoDispose()
**AutoDispose object and delegate from the cache after the code has been evaluated.**

```sql
DECLARE @result INT = SQLNET::New('1+2').AutoDispose().EvalInt()
```

> Don't worry, we have you covered! Delegate and Item are automatically disposed after a period of time without any use.

## Code(string code)
**Sets the code or expression to evaluate.**

```sql
DECLARE @sqlnet SQLNET = SQLNET::New('')
DECLARE @result INT = @sqlnet.SetCode('1+2').EvalInt()
```

## Dispose()
**Dispose object and delegate from the cache**

```sql
CREATE PROCEDURE [dbo].[select_formula]
AS
BEGIN
	DECLARE @sqlnet SQLNET = SQLNET::New('x + y')
	
	SELECT  @sqlnet
		.Val('x', ColumnValueX)
		.Val('y', ColumnValueY)
		.Eval()
	FROM TableFormula
	
	@sqlnet.Dispose()
END
```

> Don't worry, we have you covered! Delegate and Item are automatically disposed after a period of time without any use.


## Impersonate()
**Gets or sets if the code or expression should be evaluated in an impersonate context.**
```sql
CREATE PROCEDURE [dbo].[select_directiry_files] @PATH VARCHAR(255)
AS
BEGIN
    DECLARE @sqlnet SQLNET = SQLNET::New('
    var dir = new DirectoryInfo(PATH);
    return dir.GetFiles("*.*").Select(x => x.FullName).OrderBy(x => x).ToList();')
    .Val('PATH', @PATH)
	.Impersonate()

	/* OUTPUT to client */
	EXEC SQLNET_EvalResultSet @sqlnet

	/* OUTPUT in a table variable */
	DECLARE @files TABLE ( path VARCHAR(255) )
	INSERT  INTO @files
			EXEC SQLNET_EvalResultSet @sqlnet
END
```
> Impersonate the current execution context under which the routine is executing.