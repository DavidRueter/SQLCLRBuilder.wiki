Using .NET CLR (Common Library Runtime) assemblies in Microsoft SQL can be a great way to to extend the capabilities of SQL Server.

[Argue Somewhere Else](Argue Somewhere Else)

Creating and deploying .NET CLR assemblies in SQL does create some challenge.

1. CLR assemblies means that a .NET developer needs to be involved with the database.  DBA's often don't want developers in the database, yet DBA's are rarely .NET developers themselves.  This conflict limits use of CLR assemblies.

1. Managing CLR assemblies the "Microsoft way" requires use of Visual Studio:  a tool that may not be part of the normal workflow of the DBA.

1. Databases can be changed dynamically: tables, columns, indexes, stored procedures and more can all be created, removed, and modified.  Throw a CLR assembly in the mix...and things tend to become somewhat more ridged.  Modifications may require a .NET developer.  At a minimum they typically require getting out of SSMS and into Visual Studio.  And then, deploying updated assemblies to multiple databases is a challenging and time-consuming endeavor.  In other words, CLR assemblies can reduce agility.

1. Security can be compromised if CLR assemblies are not installed properly.

This SQLCLRBuilder project helps mitigate all of these concerns.