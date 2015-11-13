## Val
Set the SQL_VARIANT value for the parameter name. This method is a shortcut for SetValue.
```sql
/* SELECT 3 */
SELECT SQLNET::New().SetCode('x+1').Val('x', 2).Eval()
SELECT SQLNET::New().SetCode('x+1').SetValue('x', 2).Eval()
```

## SetValue
Set the SQL_VARIANT value for the parameter name.
```sql
SELECT SQLNET::New().SetCode('x+1').SetValue('x', 2).Eval()
SELECT SQLNET::New().SetCode('x.Length').SetValueBinary('x', 0x11).Eval()
SELECT SQLNET::New().SetCode('"ZZZ " + x').SetValueString('x', 'Projects').Eval()
```

## SetValueSQLNET
Set the SQLNET value for the parameter name
```sql
DECLARE @sqlnet SQLNET = SQLNET::New().SetCode('var list = new List<int>() { 1, 2, 3, 4}')
DECLARE @result SQLNET = @sqlnet.EvalSQLNET()

/* SELECT 4 */
SELECT SQLNET::New().SetCode('x.Count').SetValueSQLNET('x', @result).Eval()
```

## GetValue
Get the SQL_VARIANT value for the parameter name.
```sql
SELECT SQLNET::New().SetValue('x', 1).GetValue('x')
SELECT SQLNET::New().SetValue('x', 1).GetValueBigInt('x')
```