## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
 - <a href="#sql-function--better-readability">SQL Function - Better readability</a>
 - <a href="#sql-function--error-handling">SQL Function - Error handling</a>
 - <a href="#sql-function--call-stored-procedure">SQL Function - Call stored procedure</a> _(NOT Recommanded)_
 - <a href="#sql-function--modify-table-state">SQL Function - Modify table state</a> _(NOT Recommanded)_
 - <a href="#sql-function--run-dynamic-sql">SQL Function - Run dynamic SQL</a> _(NOT Recommanded)_
- <a href="#conclusion">Conclusion</a>

## Introduction
User-Defined Function (UDF) encapsulates code to make it easier to reuse. However, there are some limitations and restrictions:

* Cannot call stored procedure
* Cannot use try/catch
* Cannot modify table state
* Cannot run dynamic sql

**Eval SQL.NET** enhances function capabilities and lets you use C# language directly in T-SQL functions to overcome their limitations and restrictions.

```sql
...code...
...code...
...code...
```

## Features
- <a href="#sql-function--better-readability">SQL Function - Better readability</a>
- <a href="#sql-function--error-handling">SQL Function - Error handling</a>
- <a href="#sql-function--call-stored-procedure">SQL Function - Call stored procedure</a> _(NOT Recommanded)_
- <a href="#sql-function--modify-table-state">SQL Function - Modify table state</a> _(NOT Recommanded)_
- <a href="#sql-function--run-dynamic-sql">SQL Function - Run dynamic SQL</a> _(NOT Recommanded)_

### SQL Function – Better readability

##### Problem
You need to write a function but the code soon becomes very complex and unmaintainable.

##### Solution
Eval SQL.NET improves the readability and maintainability of complex functions by using well-known C# objects.

```sql
CREATE FUNCTION [dbo].[fn_Split]
    (
      @input VARCHAR(MAX) ,
      @pattern VARCHAR(8000) = ','
    )
RETURNS @split TABLE ( item VARCHAR(8000) )
    BEGIN
        DECLARE @regex_split SQLNET = SQLNET::New('Regex.Split(input, pattern)')
                                             .ValueString('input', @input)
                                             .Val('pattern', @pattern)

        INSERT  INTO @split
                SELECT  CAST(Value_1 AS VARCHAR(8000))
                FROM    [dbo].[SQLNET_EvalTVF_1](@regex_split)
        RETURN
    END

GO

-- SPLIT with multiple delimiters (',' and ';')
SELECT * FROM dbo.fn_Split('1, 2, 3; 4; 5', ',|;')
```

##### Discussion
For simple code, SQL syntax may work like a charm but when the code's complexity increases, less SQL is best suited for the job. It is designed to write queries, not to create long spaghetti code. We all have seen some functions that could have been written so much easier using another language like C#.

One of the most common function is probably the fn_split function. It’s not that hard to understand but thousands of variance exist and most of them are limited to only one delimiter. Using Eval SQL.NET, the fn_split function takes regular expression to split text which makes it very powerful.

##### Problem
You need to handle an error with a TRY/CATCH but you receive the SQL error:
> Invalid use of a side-effecting operator 'BEGIN TRY' within a function.

> Invalid use of a side-effecting operator 'END TRY' within a function.

> Invalid use of a side-effecting operator 'BEGIN CATCH' within a function.

> Invalid use of a side-effecting operator 'END CATCH' within a function.

##### Solution
Eval SQL.NET makes it possible to handle errors with TRY/CATCH within a T-SQL function.

```sql
CREATE FUNCTION [dbo].[fn_try_catch] ( @x INT, @y INT )
RETURNS INT
AS
    BEGIN
        RETURN SQLNET::New('
try
{
	return x / y
}
catch (Exception ex)
{
	return x;
}
').Val('x', @x).Val('y', @y).EvalInt()

    END

GO
	
-- SELECT 4
SELECT  dbo.fn_try_catch(4, 0)

-- SELECT 2
SELECT  dbo.fn_try_catch(4, 2)

```

### SQL Function – Call stored procedure

##### Problem
You need to call a procedure within a function but you receive the SQL error:
> Only functions and some extended stored procedures can be executed from within a function.

##### Solution
Eval SQL.NET makes it possible to call stored procedures within a T-SQL function.

```sql
CREATE FUNCTION [dbo].[fn_CallProcedure] ( )
RETURNS SQL_VARIANT
AS
    BEGIN
        RETURN SQLNET::New('
defaultCommand.CommandText = "[PROCEDURE_NAME]"; 
defaultCommand.CommandType = CommandType.StoredProcedure;
defaultCommand.Parameters.AddWithValue("name", name);
return defaultCommand.ExecuteScalar();
').Val('name', 'zzz').Eval()

    END
```

> Using this feature is highly **NOT RECOMMANDED**.

### SQL Function – Error handling



### SQL Function – Modify table state

##### Problem
You need to insert, update or delete data within a function but you receive the SQL error:
> User-defined functions cannot be used to perform actions that modify the database state.

##### Solution
Eval SQL.NET makes it possible to modify table state (insert, update and delete) within a T-SQL function.

```sql
CREATE FUNCTION [dbo].[fn_modify_table_state] ( @sql VARCHAR(8000) )
RETURNS INT
AS
    BEGIN
        RETURN SQLNET::New('
var s = "Data Source=XPS8700;Initial Catalog=SqlServerEval;Integrated Security=True";
using(var connection = new SqlConnection(s))
{
	connection.Open();

	using(var command = new SqlCommand(sql, connection))
	{
		return command.ExecuteNonQuery();
	}
}
').Val('sql', @sql).EvalInt()

    END

	GO
	
-- SELECT 2
SELECT  dbo.fn_modify_table_state('
   UPDATE [TableName] SET Value = -1 WHERE Name = ''zzz''')
```
> Using this feature is highly **NOT RECOMMANDED**.

### SQL Function – Run dynamic SQL

##### Problem
You need to “EXECUTE” a string within a function but you receive the SQL error:
> Invalid use of a side-effecting operator 'EXECUTE STRING' within a function.

##### Solution
Eval SQL.NET makes it possible to run “EXECUTE” and evaluate dynamic expressions within a T-SQL function.

```sql
ALTER FUNCTION [dbo].[fn_Exec_Count] ( @sql VARCHAR(8000) )
RETURNS INT
AS
    BEGIN
        RETURN SQLNET::New('
var dt = new DataTable();
var s = "Data Source=XPS8700;Initial Catalog=SqlServer_Eval;Integrated Security=True";
using(var connection = new SqlConnection(s))
{
	connection.Open();

	using(var command = new SqlCommand())
	{
		command.Connection = connection;
		command.CommandText = "EXEC(''" + sql + "'')"; 
		dt.Load(command.ExecuteReader());
		return dt.Rows.Count;
	}
}
').Val('sql', @sql).EvalInt()

    END

GO

-- SELECT 2
SELECT  dbo.fn_Exec_Count('SELECT 1 UNION SELECT 2')
```

> Using this feature is highly **NOT RECOMMANDED**.

## Conclusion
**Eval SQL.NET** improves T-SQL user defined functions by removing some of their limitations and restrictions. The code is often easier to develop and maintain with C# syntax over complex SQL. 

However, even with Eval SQL.NET, UDF still has disadvantages. The performance can be unacceptable within large queries over inline SQL. Make sure you use the right tool for the right job.

<a href="https://twitter.com/home?status=Check%20out%20the%20article%20SQL%20Server%20Function%20(UDF)!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Function-(UDF)-%257C-Execute-stored-procedure%2C-run-dynamic-SQL-and-modify-table-state-within-a-SQL-Function%0A%23sqlserver" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Function-(UDF)-%257C-Execute-stored-procedure%2C-run-dynamic-SQL-and-modify-table-state-within-a-SQL-Function" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>