# Documentation moved [here](http://eval-sql.net/overview)

## Contents
- <a href="#introduction">Introduction</a>
 - <a href="#step">Step</a>
    - <a href="#step-1---installation">Step 1 - Installation</a>
    - <a href="#step-2---arithmetic-example">Step 2 - Arithmetic Example</a>
    - <a href="#step-3---split-example">Step 3 - Split Example</a>
    - <a href="#step-4---regex-example">Step 4 - Regex Example</a>
- <a href="#api-overview">API Overview</a>
- <a href="#faq">FAQ</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
You never used Eval SQL.NET? Don’t worry, this step-by-step walkthrough will help you to understand the library. 

In short, this library allow to evaluate dynamically C# expression directly in T-SQL.

```sql
-- SELECT 3
SELECT SQLNET::New('x+y').ValueInt('x', 1).ValueInt('y', 2).EvalInt()
```

## Step
The easier way to understand a library is by trying it!

### Step 1 - Installation
First, let install the library in a test database.
- Create a new SQL Server database (using SQL Server 2012, 2014 or 2016)
- Install the latest version: [Eval SQL.NET-Install.sql](https://github.com/zzzprojects/Eval-SQL.NET/releases)
 - Change **[DATABASE_NAME]** by the newly created database name

> The script enable SQL CLR

### Step 2 - Arithmetic Example
Try these examples to see how easy is to resolve an arithmetic expression. 

Eval SQL.NET is a complete C# runtime compiler which honor operator precedence and parenthesis.

#### Using formula & variables
```sql
DECLARE @x INT = 2
DECLARE @y INT = 4
DECLARE @z INT = 6

DECLARE @result INT

SET @result = SQLNET::New('x*y+z')
                     .ValueInt('x', @x)
                     .ValueInt('y', @y)
                     .ValueInt('z', @z)
                     .EvalInt()

-- SELECT 14
SELECT  @result
```

#### Using formula & table variables
```sql
DECLARE @table TABLE ( X INT, Y INT, Z INT )

INSERT  INTO @table
VALUES  ( 2, 4, 6 ),
        ( 3, 5, 7 ),
        ( 4, 6, 8 )

-- 14
-- 22
-- 32
DECLARE @sqlnet SQLNET = SQLNET::New('x*y+z')
SELECT  @sqlnet.ValueInt('x', X)
               .ValueInt('y', Y)
               .ValueInt('z', Z)
               .EvalInt()
FROM    @table
```
#### Using table formula & variables
```sql
DECLARE @table TABLE
    (
      Formula VARCHAR(50) ,
      X INT ,
      Y INT ,
      Z INT
    )

INSERT  INTO @table
VALUES  ( 'x*y+z', 2, 4, 6 ),
        ( 'x+y*z', 2, 4, 6 ),
        ( '(x+y)*z', 2, 4, 6 )

-- 14
-- 26
-- 36
DECLARE @sqlnet SQLNET = SQLNET::New('')
SELECT  @sqlnet.Code(Formula)
               .ValueInt('x', X)
               .ValueInt('y', Y)
               .ValueInt('z', Z).EvalInt()
FROM    @table
```

### Step 3 - Split Example
You probably already had to use the fn_split function in the past to split a string with a delimiter. They exists hundreds of variance for this function which are limited to one delimiter.

Using C# code and [String.Split](https://msdn.microsoft.com/en-us/library/system.string.split.aspx) or [Regex.Split](https://msdn.microsoft.com/en-us/library/system.text.regularexpressions.regex.split(v=vs.110).aspx), you are no longer limited and can even use LINQ methods!

#### Split using single delimiter
```sql
DECLARE @s VARCHAR(MAX) = '1, 2;3, 4|5'

DECLARE @sqlnet SQLNET = SQLNET::New('s.Split(",")').ValueString('s', @s)

-- 1
-- 2;3
-- 4|5
SELECT  *
FROM    dbo.SQLNET_EvalTVF_1(@sqlnet)
```

#### Split using multiple delimiters
```sql
DECLARE @s VARCHAR(MAX) = '1, 2;3, 4|5'

DECLARE @sqlnet SQLNET = SQLNET::New('s.Split(",", ";", "|")').ValueString('s', @s)

-- 1
--  2
-- 3
--  4
-- 5
SELECT  *
FROM    dbo.SQLNET_EvalTVF_1(@sqlnet)
```

#### Split and Trim
```sql
DECLARE @s VARCHAR(MAX) = '1, 2;3, 4|5'

DECLARE @sqlnet SQLNET = SQLNET::New('s.Split(",", ";", "|")
                                       .Select(x => x.Trim())')
                                .ValueString('s', @s)

-- 1
-- 2
-- 3
-- 4
-- 5
SELECT  *
FROM    dbo.SQLNET_EvalTVF_1(@sqlnet)
```

#### Split and Trim with Regex
```sql
DECLARE @s VARCHAR(MAX) = '1, 2;3, 4|5'

DECLARE @sqlnet SQLNET = SQLNET::New('Regex.Split(s, ",|;|\|")
                                           .Select(x => x.Trim())')
                                .ValueString('s', @s)

-- 1
-- 2
-- 3
-- 4
-- 5
SELECT  *
FROM    dbo.SQLNET_EvalTVF_1(@sqlnet)
```
### Step 4 - Regex Example
We have seen in the previous example we can easily use Regex.Split. All Regex methods are also available such as “IsMatch” and “Matches”.

#### Find rows with invalid email

```sql
DECLARE @regex VARCHAR(255) = '^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$'
DECLARE @customer TABLE ( Email VARCHAR(255) )

INSERT  INTO @customer
VALUES  ( 'info@zzzprojects.com' ),
        ( 'invalid.com' ),
        ( 'sales@zzzprojects.com' )

-- "Regex" is optional, you can directly use IsMatch
DECLARE @valid_email SQLNET = SQLNET::New('Regex.IsMatch(email, pattern')
                                     .ValueString('pattern', @regex).Root()

-- SELECT 'invalid.com'
SELECT  *
FROM    @customer
WHERE   @valid_email.Val('email', Email).EvalBit() = 0
```

#### Find and insert in a table, all website from a text
```sql
DECLARE @websites TABLE ( Website VARCHAR(250) )
DECLARE @regex VARCHAR(255) = '(https?:\/\/(?:www\.|(?!www))[^\s\.]+\.[^\s]{2,}|www\.[^\s]+\.[^\s]{2,})'
DECLARE @post VARCHAR(MAX) = 'zzz ... zzz... http://zzzprojects.com ... zzzz
. zzz... https://github.com/zzzprojects/Eval-SQL.NET ... zzzz
. zzz... zzz... https://github.com/zzzprojects/Eval-Expression.NET ... zzzz
. zzz.... zzz.... zzz... https://github.com/zzzprojects/EntityFramework-Plus ... zzzz'

-- "Regex" is optional, you can directly use Matches
DECLARE @sqlnet SQLNET = SQLNET::New('Regex.Matches(input, pattern)')
                                .ValueString('input', @post)
								.ValueString('pattern', @regex)

-- INSERT result in table
INSERT  INTO @websites
        SELECT  CAST(Value_1 AS VARCHAR(250))
        FROM    dbo.SQLNET_EvalTVF_1(@sqlnet)

-- SELECT result
-- 'http://zzzprojects.com'
-- 'https://github.com/zzzprojects/Eval-SQL.NET'
-- 'https://github.com/zzzprojects/Eval-Expression.NET'
-- 'https://github.com/zzzprojects/EntityFramework-Plus'
SELECT * FROM @websites
```

## API Overview
Let take a very short overview with the API
```sql
SELECT SQLNET::New('x+y').ValueInt('x', 1).ValueInt('y', 2).EvalInt()
```

- **SQLNET**: A CLR Type created by Eval SQL.NET library
- "**::**": This is how you call static method in SQL CLR
- **New**: A static method which create a new instance of SQLNET Type
- **ValueInt**: Set a int value for a specific parameter name used in the expression
- **EvalInt**: Evaluate the expression and return a result of type INT

## FAQ
By now, you probably have a **TON** of question about security, performance. Don't worry, this library have you covered!

Read the **[FAQ](https://github.com/zzzprojects/Eval-SQL.NET/wiki/FAQ)** to get you answered.

You still have questions? info@zzzprojects.com

## Conclusion
This short introduction to Eval SQL.NET demonstrated how easy was to use C# inside SQL.

Believe it or not, this was only the peak of the Iceberg, the library have way more features and potential.