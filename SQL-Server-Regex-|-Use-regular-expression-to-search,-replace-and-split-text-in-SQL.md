## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#sql-regex---ismatch">SQL Regex - IsMatch</a>
   - <a href="#sql-regex---match">SQL Regex - Match</a>
   - <a href="#sql-regex---matches">SQL Regex - Matches</a>
   - <a href="#sql-regex---replace">SQL Regex - Replace</a>
   - <a href="#sql-regex---split">SQL Regex - Split</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
Finding or replacing text in SQL is a very frequent scenario. “LIKE” and “PATHINDEX” are often used but, unfortunately, are not close to be as much powerful and offering the same possibilities as regular expression (Regex) does.

**Eval SQL.NET** lets you use and exploit fully C# regular expression features directly in T-SQL stored procedures, functions and triggers. It’s possible to use regex in SQL search condition and select statement.


```sql
DECLARE @customer TABLE ( Email VARCHAR(255) )

INSERT  INTO @customer
VALUES  ( 'info@zzzprojects.com' ),
        ( 'invalid.com' ),
        ( 'sales@zzzprojects.com' )

DECLARE @valid_email SQLNET = SQLNET::New('Regex.IsMatch(email, 
@"^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$")')

-- SELECT 'invalid.com'
SELECT * FROM @customer WHERE @valid_email.Val('email', Email).EvalBit() = 0
```

## Features
- <a href="#sql-regex---ismatch">SQL Regex - IsMatch</a>
- <a href="#sql-regex---match">SQL Regex - Match</a>
- <a href="#sql-regex---matches">SQL Regex - Matches</a>
- <a href="#sql-regex---replace">SQL Regex - Replace</a>
- <a href="#sql-regex---split">SQL Regex - Split</a>

### SQL Regex - IsMatch
##### Problem
You need to perform a rule validation or search with a condition to find valid/invalid rows but “LIKE” and “PATHINDEX” limitations don’t cover your requirements:
- Find customer with invalid email
- Find customer with invalid phone
- Find customer with invalid website
- Validate password

##### Solution
SQL [Regex IsMatch](https://msdn.microsoft.com/en-US/library/system.text.regularexpressions.regex.ismatch.aspx)  indicates whether the regular expression finds a match in the string or not.

```sql
DECLARE @customer TABLE ( Email VARCHAR(255) )

INSERT  INTO @customer
VALUES  ( 'info@zzzprojects.com' ),
        ( 'invalid.com' ),
        ( 'sales@zzzprojects.com' )

DECLARE @valid_email SQLNET = SQLNET::New('Regex.IsMatch(email, 
@"^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$")')

-- SELECT 'invalid.com'
SELECT * FROM @customer WHERE @valid_email.Val('email', Email).EvalBit() = 0
```

### SQL Regex - Match
##### Problem
You need to extract the first occurrence from a string such as user profile description:
- Extract the first email
- Extract the first phone
- Extract the first website

##### Solution
SQL [Regex Match](https://msdn.microsoft.com/en-US/library/system.text.regularexpressions.regex.match.aspx) searches in a string for the first occurrence of the regular expression and returns the match.
```sql
DECLARE @shortDescription VARCHAR(800) = 'zzz ... zzz... http://zzzprojects.com ... zzzz'
DECLARE @website VARCHAR(255) = NULL;

IF ( @website IS NULL )
    BEGIN
	-- IF user has not specified a website, try get it from the short description
        SET @website = SQLNET::New('
string value = Regex.Match(shortDescription, 
"(https?:\/\/(?:www\.|(?!www))[^\s\.]+\.[^\s]{2,}|www\.[^\s]+\.[^\s]{2,})").Value;

return value != "" ? value : null;
')
	                          .Val('shortDescription', @shortDescription)
						      .EvalString();
    END

-- return 'http://zzzprojects.com'
SELECT @website
```

### SQL Regex - Matches
##### Problem
You need to extract all occurrences from a string such as blog post:
- Extract all emails
- Extract all phones
- Extract all websites

##### Solution
SQL [Regex Matches](https://msdn.microsoft.com/en-us/library/system.text.regularexpressions.regex.matches.aspx) searches in the string for all occurrences of the regular expression and returns all the matches.
```sql
DECLARE @post VARCHAR(800) = 'zzz ... zzz... http://zzzprojects.com ... zzzz
. zzz... https://github.com/zzzprojects/Eval-SQL.NET ... zzzz
. zzz... zzz... https://github.com/zzzprojects/Eval-Expression.NET ... zzzz
. zzz.... zzz.... zzz... https://github.com/zzzprojects/EntityFramework-Plus ... zzzz
'

DECLARE @websites TABLE ( Website VARCHAR(250) )

DECLARE @sqlnet_matchs SQLNET = SQLNET::New('
var matches = Regex.Matches(post, 
"(https?:\/\/(?:www\.|(?!www))[^\s\.]+\.[^\s]{2,}|www\.[^\s]+\.[^\s]{2,})");

var list = new List<string>();
foreach(Match match in matches)
{
	list.Add(match.Value);
}

return list;
').Val('post', @post)


INSERT  INTO @websites
        SELECT  CAST(Value_1 AS VARCHAR(250))
        FROM    dbo.SQLNET_EvalTVF_1(@sqlnet_matchs)

-- SELECT 'http://zzzprojects.com'
-- SELECT 'https://github.com/zzzprojects/Eval-SQL.NET'
-- SELECT 'https://github.com/zzzprojects/Eval-Expression.NET'
-- SELECT 'https://github.com/zzzprojects/EntityFramework-Plus'
SELECT * FROM @websites
```

### SQL Regex - Replace
##### Problem
You need to convert, remove or substitute a text with a specific format:
- Convert plain url to html link
- Remove phones
- Substitute name in text template

##### Solution
SQL [Regex Replace](https://msdn.microsoft.com/en-us/library/system.text.regularexpressions.regex.replace.aspx) searches for strings that match a regular expression pattern and replaces a value with a replacement string.

```sql
DECLARE @post VARCHAR(800) = 'website: http://zzzprojects.com'

SET @post = SQLNET::New('
var input = post;
var pattern = @"(https?:\/\/(?:www\.|(?!www))[^\s\.]+\.[^\s]{2,}|www\.[^\s]+\.[^\s]{2,})";
var replacement = "<a href=\"$1\">$1</a>";

return Regex.Replace(input, pattern, replacement);
').Val('post', @post).EvalString()

-- SELECT 'website: <a href="http://zzzprojects.com">http://zzzprojects.com</a>'
SELECT @post
```

### SQL Regex - Split
##### Problem
You need to split a string but the traditional “fn_split” method is limited and doesn’t cover your scenario:
- Use multiple delimiter
- Keep the delimiter in value
- Split the first X occurrences

##### Solution
SQL [Regex Split](https://msdn.microsoft.com/en-US/library/system.text.regularexpressions.regex.split.aspx) lets you split a string into an array of substrings using a regular expression.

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
**Eval SQL.NET** offers all advanced C# regular expression features in T-SQL statements and search conditions. Even more, you can use C# syntax to return from SQL what you really want and not only the regex result.

While it should never replace scenarios where pure SQL operators/functions such as “LIKE” and “PATHINDEX” are sufficient, Eval SQL.NET will help you easily cover all unsupported ones.

<a href="https://twitter.com/home?status=Check%20out%20the%20article%20SQL%20Server%20Regex!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Regex-%257C-Use-regular-expression-to-search%2C-replace-and-split-text-in-SQLhttps://github.com/zzzprojects/Eval-SQL.NET/wiki/SQL-Server-File-Operation-%7C-xp_cmdshell-alternative-to-read-and-write-files-in-SQL" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-Regex-%257C-Use-regular-expression-to-search%2C-replace-and-split-text-in-SQL" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>