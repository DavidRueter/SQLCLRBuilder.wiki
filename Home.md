Using .NET CLR (Common Library Runtime) assemblies in Microsoft SQL can be a great way to to extend the capabilities of SQL Server.

[Argue Somewhere Else](Argue Somewhere Else)

Some people have a very narrow view of how SQL should be used:  for storage of data only...and maybe for enforcing referential integrity and possibly for CRUD (Create, Retrieve, Update and Delete) procedures.  These people would say that any other functionality belongs in the application, and does not belong in the database.

Other people have a much broader view of how SQL should be used:  for storage of data, enforcing referential integrity, and CRUD procedures, but also for manipulating data, managing access control, and implementing business rules that interact with data.

Still other people see that SQL can be used as an application server that can provide a wide range of functionality.

Your appetite for using SQL CLR will depend on what kind of view you have of the appropriate use of SQL.  If you are a "data only" person, you may be opposed to using SQL CLR assemblies at all.  But even then, there are a number of useful thinks you can do with a CLR assembly that may tempt you to change your mind.

My point is this:  .NET CLR assemblies in MSSQL can be misused, and may not be the right tool for every environment or every problem.  At the same time, .NET CLR assemblies are incredibly useful, and when used appropriately, can add a great deal of agility to your MSSQL-based applications and environments.