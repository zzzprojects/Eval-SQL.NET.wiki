**Optional stored procedure for License and EvalManager configuration**

```sql
CREATE PROCEDURE SQLNET_GlobalConfiguration
AS
BEGIN
    -- The procedure is automatically called when the server restart/assembly load
    -- If the assembly is already loaded, a manual execution is required
	-- EXEC SQLNET_Configuration
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	-- SELECT 1
	SELECT @isValid

	SELECT SQLNET::New('
EvalManager.DefaultContext.RegisterAlias("MyMath", "Math");
Evalmanager.ExpireCacheDelay = TimeSpan.FromMinutes(5);
EvalManager.SlidingExpirationDelegate = TimeSpan.FromHours(3);
EvalManager.SlidingExpirationItem = TimeSpan.FromMinutes(1);
return true;
').Eval()

END
```