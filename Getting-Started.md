##Evaluate C# code and expression in T-SQL stored procedure, function and trigger##

**Extend SQL with the full C# Syntax and get the best of both languages:**

- Access to .NET features and objects
 - LINQ
 - Math
 - Regex
 - String Interpolation
 - Web Service
- Evaluate expression at runtime
 - Use column value as formula
 - Use column value as parameter
- Perform File Operation
 - Replace xp_cmdshell with C# Syntax
 - Use DirectoryInfo, FileInfo
 - Impersonate context
- T-SQL Function Enhancement
 - Error Handling (Try/Catch)
 - Call stored procedure
 - Modify Table State
 - Run dynamic SQL
 
    
```sql
DECLARE @tableFormula TABLE
    (
      Formula VARCHAR(255) ,
      X INT ,
      Y INT ,
      Z INT
    )

INSERT  INTO @tableFormula
VALUES  ( 'x+y*z', 1, 2, 3 ),
        ( '(x+y)*z', 1, 2, 3 )

-- SELECT 7
-- SELECT 9
SELECT  SQLNET::New(Formula).Val('x', X).Val('y', Y).Val('z', Z).EvalInt()
FROM    @tableFormula
```

## Download
**[SQLNET.zip](https://github.com/zzzprojects/Eval-SQL.NET/releases)**

_Minimum Requirements_
- SQL CLR Permission Level: **SAFE**
- SQL 2012
- .NET Framework 4.0