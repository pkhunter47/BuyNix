# BuyNix — Supermarket Management System

BuyNix is a Windows desktop application built with C# and Windows Forms. It connects to SQL Server for the application's account and product workflows.

## Included modules

- Admin sign-in and administration screens
- Seller registration, sign-in, and item management screens
- User registration, sign-in, and product browsing screens
- Food, fashion, and gadget catalog screens
- SQL Server access through `Microsoft.Data.SqlClient`

## Technology

- C#
- .NET 8 for Windows
- Windows Forms
- Microsoft SQL Server
- Microsoft.Data.SqlClient 5.2.2

## Run locally

1. Use Windows with Visual Studio 2022 and the .NET 8 SDK installed.
2. Open `SuperMArketManagementSystem(BuyNix).sln`.
3. Restore the NuGet packages.
4. Configure the SQL Server connection strings in the form code for your own SQL Server instance, then create the databases and tables expected by the application.
5. Build and run the Windows Forms project.

The included `SQLQuery2.sql` is a query sample; it is not a complete database schema or setup script.

## Repository contents

The solution, C# form code, generated Windows Forms designers and resources, SQL query, screenshots archive, and original project archive are included.

## Setup and security note

This is a student project snapshot. The source contains hard-coded SQL Server connection settings, and some SQL queries are assembled from text-box input. Update the database configuration and use parameterized queries before connecting real user data or deploying it.

---
