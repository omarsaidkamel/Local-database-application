# ERASD Member Database — Windows Forms

A C# desktop application created for the Egyptian Radio Amateurs Society for Development (ERASD), with forms for adding, finding and deleting member records.

## Stack and structure

- Windows Forms and **.NET Framework 4.0 Client Profile**.
- SQL Server Express accessed through `SqlConnection`.
- [WindowsFormsApplication1.sln](WindowsFormsApplication1.sln): solution entry point.
- [ADD.cs](WindowsFormsApplication1/ADD.cs): member entry.
- [search.cs](WindowsFormsApplication1/search.cs): lookup and record actions.

## Prepare a local development copy

1. Use Windows, Visual Studio with C# desktop support, and a compatible SQL Server Express installation.
2. Open the solution and provide the required .NET Framework targeting support, or retarget a separate working copy.
3. Prepare a **test database** with the schema expected by the SQL statements in the forms. Do not use real member records for a demo.
4. Update the form connection strings to reference that same local database. `ADD.cs` and `search.cs` currently point to differently spelled MDF filenames under `C:\database`.
5. Build and run with `F5` after the connection/schema configuration is complete.

## Example walkthrough

Using fictional data, add a sample member, search for the same identifier, inspect the displayed fields, then exercise deletion against that sample record. Keep a backup of the test database while experimenting.

## Current limitations

Database provisioning is not automated, and the existing absolute MDF paths are machine-specific. The SQL and validation logic need review before using the project with real records. A fresh checkout is therefore not a one-click database setup. No sanitized application screenshots are included.
