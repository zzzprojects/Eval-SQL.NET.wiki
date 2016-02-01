## Free VS Pro
Every month, a **[FREE trial](https://github.com/zzzprojects/Eval-SQL.NET/releases)** of the PRO version is available to let you evaluate all its features without limitations.

Features | FREE Version | PRO Version
------------ | :-------------: | :-------------:
Maximum Characters | 50 | Unlimited
Commercial License | No | Yes
Support & Upgrades (1 year) | No | Yes

Learn more about the **[PRO Version](http://eval-sql.net/#pro)**

## Setup License
Upon purchase completion, an email will be sent with your license key information.
```sql
ALTER PROCEDURE SQLNET_GlobalConfiguration
AS
BEGIN
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')
END

-- Automatically called if the Eval SQL.NET has not been used yet,
-- otherwise require manual action
-- EXEC SQLNET_GlobalConfiguration
```


[getting_started]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Getting-Started
[eval]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Eval
[value]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Value
[syntax_supported]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Syntax-Supported
[options_instance]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Instance
[options_global]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/Options-Global
[pro_license]: https://github.com/zzzprojects/Eval-SQL.NET/wiki/PRO-License
[pro_external]: http://eval-sql.net/#pro
[website]: http://eval-sql.net/
