## Configuration
The default context is used to evaluate code or expression

Under some circumstances, you may want to change the EvalContext default behavior.


```sql
ALTER PROCEDURE SQLNET_GlobalConfiguration
AS
BEGIN
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	SELECT SQLNET::New('
EvalManager.DefaultContext.RegisterAlias("MyMath", "Math");
return true;
').Eval()
END

-- EXEC SQLNET_GlobalConfiguration
```

>Learn more about EvalContext customization on Eval Expression.NET Wiki:
- [EvalContext - Register & Unregister](https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Register-&-Unregister)
- [EvalContext - Options](https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Options)

## ExpireCacheDelay
Sets a span of time within the next time the ExpireCache method is invoked to evict inactive cache item.

## SlidingExpirationDelegate
Sets a span of time within which a delegate must be accessed before it evicted from the cache

```sql
ALTER PROCEDURE SQLNET_GlobalConfiguration
AS
BEGIN
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	SELECT SQLNET::New('
EvalManager.SlidingExpirationDelegate = TimeSpan.FromHours(3);
return true;
').Eval()
END

-- EXEC SQLNET_GlobalConfiguration
```

## SlidingExpirationItem
Sets a span of time within which an item must be accessed before it evicted from the cache

```sql
ALTER PROCEDURE SQLNET_GlobalConfiguration
AS
BEGIN
	DECLARE @isValid BIT = SQLNET::AddLicense('[LicenseName]', '[LicenseKey]')

	SELECT SQLNET::New('
EvalManager.SlidingExpirationItem = TimeSpan.FromMinutes(1);
return true;
').Eval()
END

-- EXEC SQLNET_GlobalConfiguration
```