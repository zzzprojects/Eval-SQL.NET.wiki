Optional stored procedure for License and Global configuration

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
```