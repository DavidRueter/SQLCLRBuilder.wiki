With SQLCLR Builder you can create, modify, and maintain CLR assemblies in SQL using only SSMS and stored procedures.  (You don't need to use Visual Studio.)

Using .NET CLR (Common Library Runtime) assemblies in Microsoft SQL can be a great way to to extend the capabilities of SQL Server.  

[Argue Somewhere Else](Argue Somewhere Else)

However, creating and deploying .NET CLR assemblies in SQL does create some challenge.

1. CLR assemblies means that a .NET developer needs to be involved with the database.  DBA's often don't want developers in the database, yet DBA's are rarely .NET developers themselves.  This conflict limits use of CLR assemblies.

1. Managing CLR assemblies the "Microsoft way" requires use of Visual Studio:  a tool that may not be part of the normal workflow of the DBA.

1. Databases can be changed dynamically: tables, columns, indexes, stored procedures and more can all be created, removed, and modified.  Throw a CLR assembly in the mix...and things tend to become somewhat more ridged.  Modifications may require a .NET developer.  At a minimum they typically require getting out of SSMS and into Visual Studio.  And then, deploying updated assemblies to multiple databases is a challenging and time-consuming endeavor.  In other words, CLR assemblies can reduce agility.

1. Security can be compromised if CLR assemblies are not installed properly.

1. Setting up new server or new database can be tricky, as all configuration for the CLR assemblies need to be added (by hand).

1.) Database-centric change control doesn't have visibility into CLR assembly changes.

This SQLCLR Builder project helps mitigate all of these concerns.  It allows creation of a stored procedure that actually contains the C# source code for a SQL CLR assembly.  When executed, the stored procedure builds the C# source, creates the assembly, creates the wrapper stored procedures, and creates security objects (asymmetric keys, corresponding deactivated logins, etc.)

In this way execution of a single stored procedure does everything that is required to install or update a CLR assembly--and do it properly.  (It does not just set the database to TRUSTWORTHY, but rather follows recommended security practices.)

This approach also makes maintaining CLR assemblies easier for the SQL DBA.  Since the C# source is stored within a stored procedure, changes to the CLR assembly can be made by simply modifying the stored procedure and executing it.  Visual Studio does not need to be used for either the modification or the deployment of the updated assembly.  This saves time, and reduces complexity and the risk of errors.