## Code
**Gets or sets the code or expression to evaluate.**
- Code(string code)
- GetCode()

```sql
/* Eval and create a new SQLNET object  */
DECLARE @sqlnet SQLNET = SQLNET::New('var list = new List<int>() { 1, 2, 3, 4}')
DECLARE @result SQLNET = @sqlnet.EvalSQLNET()

/* Re-use the value previously resolved in another expressions */
SELECT @result.Code('value.Count').Eval()
```

## Cache
**Get or sets if the code and delegate should be cached**
- Cache(bit) // default = 1
- GetUseCache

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

## Dispose
- Dispose()
- DisposeAll()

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

## Impersonate
**Gets or sets if the code or expression should be evaluated in an impersonate context.**
- Impersonate(bit) // default = 0
- GetImpersonate()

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

## DelegateExpiration
- DelegateExpiration
- GetDelegateExpiration()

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

## ObjectExpiration
- ObjectExpiration
- GetObjectExpiration()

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