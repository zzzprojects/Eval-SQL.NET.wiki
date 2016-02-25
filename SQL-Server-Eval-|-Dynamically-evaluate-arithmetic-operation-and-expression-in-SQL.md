## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#sql-eval---arithmetic--math-expression">SQL Eval - Arithmetic / Math Expression</a>
   - <a href="#sql-eval---dynamic-expression">SQL Eval - Dynamic Expression</a>
   - <a href="#sql-eval---framework-class-library">SQL Eval - Framework class Library</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
How to evaluate an arithmetic expression in SQL Server is a common subject. There are several reasons why an "Eval" function like JavaScript could be useful in SQL such as evaluating trusted user custom report formula.

Multiple partial solutions exists like using "EXEC(Transact-SQL)" which is limited, cannot be used inside SELECT statement and lead to SQL Injection or using an homemade functions which, most of time, fail at supporting simple operator priority and parenthesis.

**SQL Eval.NET** is a complete solution which, not only lets you evaluate dynamic arithmetic expression, but lets you use the full C# language directly in T-SQL stored procedures, functions and triggers.

```sql
DECLARE @tableFormula TABLE (Formula VARCHAR(255), X INT, Y INT, Z INT)

INSERT  INTO @tableFormula
VALUES  ( 'x+y*z', 1, 2, 3 ),
        ( '(x+y)*z', 1, 2, 3 )

-- Select_0: 7
-- Select_1: 9
SELECT  SQLNET::New(Formula).ValueInt('x', X).ValueInt('y', Y).ValueInt('z', Z).EvalInt()
FROM    @tableFormula
```

## Features
- <a href="#sql-eval---arithmetic-operation">SQL Eval - Arithmetic Operation</a>
- <a href="#sql-eval---dynamic-expression">SQL Eval - Dynamic Expression</a>
- <a href="#sql-eval---framework-class-library">SQL Eval - Framework class Library</a>

### SQL Eval - Arithmetic / Math Expression
##### Problem
You need to evaluate a dynamic arithmetic operation specified by a trusted user or check a dynamic rule:
- Dynamic report calculation field
- Dynamic report query filter
- Dynamic rule validation

##### Solution
Eval SQL.NET supports all C# operators including operators precedence and parenthesis. It also **scalable** and **3-20x faster** then User-Defined Function and allow to evaluate an expression ONE MILLION times under a second.

```sql
DECLARE @items TABLE (Quantity INT, Price MONEY)

INSERT  INTO @items
VALUES  ( 2, 10 ),
        ( 9, 6 ),
        ( 15, 2 ),
        ( 6, 0 ),
        ( 84, 5 )

DECLARE @customColumn SQLNET = SQLNET::New('(quantity * price).ToString("$#.00")')
DECLARE @customFilter SQLNET = SQLNET::New('quantity > 3 && price > 0')

-- Select_0: 9, 6.00, $54.00
-- Select_1: 15, 2.00, $30.00
-- Select_2: 84, 5.00, $420.00
SELECT  * ,
        @customColumn.ValueInt('quantity', Quantity).Val('price', Price).EvalString()
FROM    @items
WHERE   @customFilter.ValueInt('quantity', Quantity).Val('price', Price).EvalBit() = 1
```
### SQL Eval - Dynamic Expression
##### Problem
You need to evaluate and execute a dynamic SQL expression which requires more than basic arithmetic operators
- if/else
- switch/case
- try/catch

##### Solution
Eval SQL.NET is **flexible** and supports almost all C# keywords and features including:
- Anonymous Type
- Generic Type
- Lambda Expression
- LINQ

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
   ').ValueInt('x', @x).ValueInt('y', @y).ValueInt('z', @z).EvalInt()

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
You have a complex SQL and you know C# Syntax could make this problem very easy
- Regex
- DirectoryInfo / FileInfo
- String.Format

##### Solution
Eval SQL.NET improve **readability** and **maintainability** of complex SQL. It supports all [.NET framework class libraries](https://msdn.microsoft.com/en-us/library/gg145045.aspx) (FCL) that are supported by [SQL CLR Framework Libraries](https://msdn.microsoft.com/en-us/library/ms403279.aspx).

```sql
-- CREATE test
DECLARE @t TABLE (Id INT , Input VARCHAR(MAX))
INSERT  INTO @t VALUES  ( 1, '1, 2, 3; 4; 5' ), ( 2, '6;7,8;9,10' )

-- SPLIT with many delimiters: ',' and ';'
DECLARE @sqlnet SQLNET = SQLNET::New('Regex.Split(input, ",|;")')

SELECT  *
FROM    @t AS A
        CROSS APPLY ( SELECT    *
                      FROM      dbo.SQLNET_EvalTVF_1(@sqlnet.ValueString('input', Input))
                    ) AS B
```

## Conclusion
Eval SQL.NET can really be seen in SQL Server as the function “eval()” JavaScript equivalent. Unlike common solutions limited to very simple SQL math expressions, Eval SQL.NET features go way beyond:
- Access to C# operators
- Access to C# keywords
- Access to C# objects

<a href="https://twitter.com/home?status=Check%20out%20the%20article%20SQL%20Server%20Eval!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Eval-%257C-Dynamically-evaluate-arithmetic-operation-and-expression-in-SQL%0A%23sqlserver%20%23sqlclr" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Eval-%257C-Dynamically-evaluate-arithmetic-operation-and-expression-in-SQL" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>