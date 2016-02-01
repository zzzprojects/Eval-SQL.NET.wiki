## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#sql-eval---arithmetic-operation">SQL Eval - Arithmetic Operation</a>
   - <a href="#sql-eval---dynamic-expression">SQL Eval - Dynamic Expression</a>
   - <a href="#sql-eval---framework-class-library">SQL Eval - Framework class Library</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
Evaluating arithmetic statements in SQL Server is a common subject. There are several reasons why an “Eval” function like JavaScript could be useful in SQL such as evaluating trusted user custom report formula.

There exists multiple partial solutions like using “EXEC(Transact-SQL)” that are limited, cannot be used inside SELECT statement and lead to SQL Injection or use of homemade functions which, most of time, fail at supporting simple operator priority and parenthesis.

**SQL Eval.NET** is a complete solution which, not only lets you evaluate dynamic arithmetic expression, but lets you use the full C# language directly in T-SQL stored procedures, functions and triggers.

```sql
CREATE PROCEDURE [dbo].[Select_Formula]
    @formula VARCHAR(50),
    @x INT ,
    @y INT ,
    @z INT
AS
    BEGIN
        DECLARE @result INT
        SET @result = SQLNET::New(@formula)
								.Val('x', @x)
								.Val('y', @y)
								.Val('z', @z)
								.EvalInt()
        SELECT  @result
    END

GO

-- SELECT 7
EXEC Select_Arithmetic 'x+y*z', 1, 2, 3

-- SELECT 9
EXEC Select_Arithmetic '(x+y)*z', 1, 2, 3
```

## Features
- <a href="#sql-eval---arithmetic-operation">SQL Eval - Arithmetic Operation</a>
- <a href="#sql-eval---dynamic-expression">SQL Eval - Dynamic Expression</a>
- <a href="#sql-eval---framework-class-library">SQL Eval - Framework class Library</a>

### SQL Eval - Arithmetic Operation
##### Problem
You need to execute a dynamic arithmetic operation specified by a trusted user or to make a rule validation:
- Custom report calculation field
- Custom report query filter
- Custom rule validation

##### Solution
Eval SQL.NET supports C# operators including operators precedence and parenthesis.

```sql
DECLARE @items TABLE
    (
      Quantity INT ,
      Price MONEY
    )

INSERT  INTO @items
VALUES  ( 2, 10 ),
        ( 9, 6 ),
        ( 15, 2 ),
        ( 6, 0 ),
        ( 84, 5 )

DECLARE @customColumn SQLNET = SQLNET::New('(quantity * price).ToString("$#.00")')
DECLARE @customFilter SQLNET = SQLNET::New('quantity > 3 && price > 0')

-- SELECT 9, 6.00, $54.00
-- SELECT 15, 2.00, $30.00
-- SELECT 84, 5.00, $420.00
SELECT  * ,
        @customColumn.Val('quantity', Quantity).Val('price', Price).EvalString()
FROM    @items
WHERE   @customFilter.Val('quantity', Quantity).Val('price', Price).EvalBit() = 1
```
### SQL Eval - Dynamic Expression
##### Problem
You need to execute a SQL expression dynamically which requires more than only arithmetic operator:
- if/else
- switch/case
- try/catch

##### Solution
Eval SQL.NET supports C# keywords and features including generic type, lambda expression and LINQ.

```sql
CREATE PROCEDURE [dbo].[Select_Switch] @x INT, @y INT, @z INT
AS
    BEGIN
        DECLARE @result INT

        SET @result = SQLNET::New('
switch(x)
{
	case 1: return y + z;
	case 2: return y - z;
	case 3: return y * z;
	default: return Convert.ToInt32(y ^^ z); // Pow
}
   ').Val('x', @x).Val('y', @y).Val('z', @z).EvalInt()

        SELECT  @result
    END

GO

-- RETURN 5
EXEC Select_Switch 1, 2, 3
-- RETURN -1
EXEC Select_Switch 2, 2, 3
-- RETURN 6
EXEC Select_Switch 3, 2, 3
-- RETURN 8
EXEC Select_Switch 4, 2, 3

```

### SQL Eval - Framework class Library
##### Problem
You need to execute a code and you know this can be easily done with C# object:
- Regex
- DirectoryInfo / FileInfo
- String.Format

##### Solution
Eval SQL.NET supports all [.NET framework class libraries](https://msdn.microsoft.com/en-us/library/gg145045.aspx) (FCL) that are supported by [SQL CLR Framework Libraries](https://msdn.microsoft.com/en-us/library/ms403279.aspx).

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

## Conclusion
Eval SQL.NET can really be seen in SQL Server as the function “eval()” JavaScript equivalent. Unlike common solutions limited to very simple SQL math expressions, Eval SQL.NET features go way beyond:
- Access to C# operators
- Access to C# keywords
- Access to C# objects

<a href="https://twitter.com/home?status=Check%20out%20the%20article%20SQL%20Server%20Eval!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Eval-%257C-Dynamically-evaluate-arithmetic-operation-and-expression-in-SQL%0A%23sqlserver" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Eval-%257C-Dynamically-evaluate-arithmetic-operation-and-expression-in-SQL" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>