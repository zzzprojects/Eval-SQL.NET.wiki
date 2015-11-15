## Value
**Set a value for a specific key. If the key already exists, the value is overridden.**
- Val(string key, object value)
- Value(string, object value)
- ValueBinary(string key, byte[] value)
- ValueString(string key, string value)
- ValueXml(string key, SqlXml value)
Set the SQL_VARIANT value for the parameter name.

```sql
SELECT SQLNET::New().SetCode('x+1').Val('x', 2).Eval()
SELECT SQLNET::New().SetCode('x+1').Value('x', 2).Eval()
SELECT SQLNET::New().SetCode('x.Length').ValueBinary('x', 0x11).Eval()
SELECT SQLNET::New().SetCode('"ZZZ " + x').ValueString('x', 'Projects').Eval()
```
> Use ValueString over Val method if the length is greater than 8000.

## SetValueSQLNET
Set the SQLNET value for the parameter name
```sql
DECLARE @sqlnet SQLNET = SQLNET::New().SetCode('var list = new List<int>() { 1, 2, 3, 4}')
DECLARE @result SQLNET = @sqlnet.EvalSQLNET()

/* SELECT 4 */
SELECT SQLNET::New().SetCode('x.Count').SetValueSQLNET('x', @result).Eval()
```

## GetValue
**Get the value for the specified key.**
- GetValue(string key)
- GetValueBigInt(string key)
- GetValueBit(string key)
- GetValueInt(string key)
- GetValueSmallInt(string key)
- GetValueString(string key)
- GetValueTinyInt(string key)

```sql
SELECT SQLNET::New().SetValue('x', 1).GetValue('x')
SELECT SQLNET::New().SetValue('x', 1).GetValueBigInt('x')
```