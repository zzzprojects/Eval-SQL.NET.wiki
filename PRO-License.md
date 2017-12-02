# Documentation moved [here](http://eval-sql.net/licensing)

Features | PRO Version
------------ | :-------------: |
Maximum Characters | Unlimited
Commercial License | Yes
Support & Upgrades (1 year) | Yes

Learn more about the **[PRO Version](http://eval-sql.net/#pro)**

## Setup License
Upon purchase completion, an email will be sent with your license key information.
```sql
CREATE PROCEDURE SQLNET_Configuration
AS
BEGIN
	-- The procedure is automatically called when the server restart/assembly load
	-- If the assembly is already loaded, a manual execution is required
	-- EXEC SQLNET_Configuration
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	-- SELECT 1
	SELECT @isValid
END
```

_We recommend to always re-install the Eval-SQL.NET Script after enabling the license to ensure everything work if the server restart._

You can verify if the license is valid with the following command

```sql
-- RETURN 1 if the license is valid.
SELECT SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')
```