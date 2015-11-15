##Evaluate C# code and expression in T-SQL stored procedure, function and trigger##

**Extend SQL with the full C# Syntax and get the best of both languages:**

- Access to .NET objects
	- Math
	- Regex
	- String.Format
- Evaluate expression at runtime
	- Use column value as code
	- Use column value as parameter
- Perform IO Operation
	- Replace xp_cmdshell with C# Syntax
	- DirectoryInfo
	- FileInfo
	- Impersonate
- Function Improvment
	- Modify Table State
	- Try/Catch Error Handling
    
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

## Download
**[SQLNET.zip](https://zzzprojects.uservoice.com/forums/327759-eval-expression-net) <sub>(~525 KB)</sub>** 

*FREE Version - up to 50 characters

## Requirement
- SQL 2012+
- .NET Framework 4+ installed
- Enable SQL CLR

[getting_started]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Home
[eval]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Eval
[value]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Value
[options_instance]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Instance
[options_global]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Global
[pro_license]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/PRO-License
[website]: http://eval-sql.net/