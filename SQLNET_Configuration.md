**Optional stored procedure for License and Global configuration**

The stored procedure is automatically called the first time the Eval SQL.NET library is used.

```sql
ALTER PROCEDURE SQLNET_GlobalConfiguration
AS
BEGIN
	-- The procedure is automatically called when the server restart / assembly is created
	-- If the assembly is already loaded, a manual execution is required for the first time
	-- EXEC SQLNET_Configuration
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	-- SELECT 1
	SELECT @isValid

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