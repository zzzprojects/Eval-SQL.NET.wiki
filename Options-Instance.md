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
CREATE PROCEDURE [dbo].[select_formula]
AS
BEGIN
	SELECT  SQLNET::New('x + y')
		.Val('x', ColumnValueX)
		.Val('y', ColumnValueY)
		.Eval()
	FROM TableFormula
END
```
> Impersonate the current execution context under which the routine is executing.