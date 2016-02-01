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
CREATE PROCEDURE SQLNET_Configuration
AS
BEGIN
	-- The procedure is automatically called when the server restart / assembly is created
	-- If the assembly is already loaded, a manual execution is required for the first time
	-- EXEC SQLNET_Configuration
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	-- SELECT 1
	SELECT @isValid
END
```