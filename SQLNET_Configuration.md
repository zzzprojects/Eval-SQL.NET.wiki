**Optional stored procedure for License and Global configuration**

The stored procedure is automatically called the first time the Eval SQL.NET library is used.

```sql
ALTER PROCEDURE SQLNET_GlobalConfiguration
AS
BEGIN
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	SELECT SQLNET::New('
EvalManager.DefaultContext.RegisterAlias("MyMath", "Math");
EvalManager.SlidingExpirationDelegate = TimeSpan.FromHours(3);
EvalManager.SlidingExpirationItem = TimeSpan.FromMinutes(1);
return true;
').Eval()
END

-- Automatically called if the Eval SQL.NET has not been used yet,
-- otherwise require manual action
-- EXEC SQLNET_GlobalConfiguration

```