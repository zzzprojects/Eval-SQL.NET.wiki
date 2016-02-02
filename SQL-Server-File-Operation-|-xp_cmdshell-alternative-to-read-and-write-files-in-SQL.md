## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#sql-file-operation--better-flexibility">SQL File Operation - Better flexibility</a>
   - <a href="#sql-file-operation--better-maintainability">SQL File Operation - Better maintainability</a>
   - <a href="#sql-file-operation--better-readability">SQL File Operation - Better readability</a>
   - <a href="#sql-file-operation--better-security">SQL File Operation - Better security</a>
- <a href="#real-life-scenarios">Real Life Scenarios</a>
- <a href="#conclusion">Conclusion</a>

## Introduction

Reading and writing files are basic requirements for importing/exporting data through SQL server jobs. The xp_cmdshell stored procedure is often used but not a lot of developers and DBA are comfortable coding with it. The syntax makes the code often ugly, hard to develop and expensive to maintain due to the lack of good documentation, flexibility and understanding. 

Some DBA don’t recommend and even ban all use of the procedure xp_cmdshell from their environment due to security issues.

**Eval SQL.NET** allows you to use C# features and objects such as FileInfo and DirectoryInfo directly in T-SQL and improves code readability. It’s the safest alternative to replace xp_cmdshell to access external resources by letting impersonate the current user context.

It's safe and easy to use.
```sql
CREATE PROCEDURE [dbo].[select_read_directory_files]
    @DirectoryPath VARCHAR(255)
AS
BEGIN
    DECLARE @sqlnet SQLNET = SQLNET::New('
    var dir = new DirectoryInfo(PATH);
    return dir.GetFiles("*.*")
              .Select(x => new { 
                                  FilePath = x.FullName, 
                                  FileContent =  File.ReadAllText(x.FullName)
                                })
              .OrderBy(x => x.FullName)
              .ToList();').Impersonate().Val('PATH', @DirectoryPath)

    -- SELECT [FilePath], [FileContent] FROM [@DirectoryPath] ORDER BY FullName
    EXEC SQLNET_EvalResultSet @sqlnet
END
```

## Features
- <a href="#sql-file-operation--better-flexibility">SQL File Operation - Better flexibility</a>
- <a href="#sql-file-operation--better-maintainability">SQL File Operation - Better maintainability</a>
- <a href="#sql-file-operation--better-readability">SQL File Operation - Better readability</a>
- <a href="#sql-file-operation--better-security">SQL File Operation - Better security</a>

### SQL File Operation – Better flexibility

##### Problem
You need to perform file operations but SQL xp_cmdshell limits you.
- Return multiple column result back
- Passing parameter easier
- Impersonation

##### Solution
Eval SQL.NET lets you use C# language and makes file operations very easy to perform.

```sql
DECLARE @FileInfo TABLE
    (
      FilePath VARCHAR(255) ,
      FileContent VARCHAR(MAX)
    )

-- REQUIRE EXTERNAL_ACCESS permission
DECLARE @sqlnet SQLNET = SQLNET::New('
string path = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);

var dir = new DirectoryInfo(path);
return dir.GetFiles("*.*").Select(x =>
                              new Tuple<string, string>(x.FullName,
                                                        File.ReadAllText(x.FullName)))
                          .OrderBy(x => x).ToList();').Impersonate()

-- SELECT Path, FileText FROM DesktopFiles ORDER BY File.Fullname
INSERT  INTO @FileInfo
        EXEC dbo.SQLNET_EvalResultSet @sqlnet

SELECT  *
FROM    @FileInfo
```

### SQL File Operation – Better maintainability

##### Problem
You need to develop a file operation but you're afraid your code will be very hard to maintain.

##### Solution
Eval SQL.NET improves the maintainability by letting you use well known and well documented C# objects such as DirectoryInfo and FileInfo.

```sql
-- BACKUP all ".txt" files created before 3 days ago
-- RETURN the number of files affected

SELECT SQLNET::New('
string path = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
string backupPath = Path.Combine(path, "Backup_" + DateTime.Now.ToString("yyyyMMdd"));

DirectoryInfo desktopDirectory = new DirectoryInfo(path);
DirectoryInfo backupDirectory = new DirectoryInfo(backupPath);

// ENSURE the directory exists
backupDirectory.Create();

// GET file to backup
var backupFiles = desktopDirectory.GetFiles("*.txt")
                                  .Where(x => x.CreationTime < DateTime.Now.AddDays(-3))
								  .ToList();

// COPY files to backup directory
backupFiles.ForEach(x => x.CopyTo(x.FullName.Replace(path, backupPath)));

// RETURN the number of affected files
return backupFiles.Count;
').Impersonate().EvalInt()
```

### SQL File Operation – Better readability

##### Problem
You need to perform file operations but the code soon becomes hard to understand and to change.

##### Solution
Eval SQL.NET improves the readability by letting you use well known C# objects that wrap logic such as DirectoryInfo and FileInfo.

```sql
...code...
...code...
...code...
```

### SQL File Operation – Better security

##### Problem
You need to perform file operations but you don’t want to enable xp_cmdshell in your SQL Server.

##### Solution
Eval SQL.NET  lets you perform file operations and change the security context to impersonate the credential of the one who runs the T-SQL statements.

```sql
...code...
...code...
...code...
```

##Conclusion

Eval SQL.NET grants you easy access to external resources through the C# language in T-SQL jobs and objects.

It’s a safe SQL alternative to xp_cmdshell and offers multiple advantages:

- **Improve Flexibility**: Access to C# Language in SQL
- **Improve Maintainability**: FileInfo and DirectoryInfo are well-known/documented objects
- **Improve Readability**: C# is without a doubt easier to read than T-SQL for complex code
- **Improve Security**: Impersonate user context


<a href="https://twitter.com/home?status=Check%20out%20the%20article%20SQL%20Server%20File%20Operation!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-File-Operation-%257C-xp_cmdshell-alternative-to-read-and-write-files-in-SQL%0A%23sqlserver" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEval-SQL.NET%2Fwiki%2FSQL-Server-File-Operation-%257C-xp_cmdshell-alternative-to-read-and-write-files-in-SQL" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>