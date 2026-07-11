# Errata: Page 86, Task 2, Step 1 (Create the Initial Migration)

The book instructs you to navigate to the `EF10_Activity0301` project directory before running:

```
dotnet ef migrations add initial-migration --project ../EF10_AWDBLibrary --startup-project .
```

If this command fails, double check that your terminal is actually in that directory first.

If you prefer, you can instead use the Visual Studio Package Manager Console. Select `EF10_AWDBLibrary` in the "Default project" dropdown, then run:

```
Add-Migration initial-migration
```
