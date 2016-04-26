Some people have a very narrow view of how SQL should be used:  for storage of data only...and maybe for enforcing referential integrity and possibly for CRUD (Create, Retrieve, Update and Delete) procedures.  These people would say that any other functionality belongs in the application, and does not belong in the database.

Other people have a much broader view of how SQL should be used:  for storage of data, enforcing referential integrity, and CRUD procedures, but also for manipulating data, managing access control, and implementing business rules that interact with data.

Still other people see that SQL can be used as an application server that can provide a wide range of functionality.

Your appetite for using SQL CLR will depend on what kind of view you have of the appropriate use of SQL.  If you are a "data only" person, you may be opposed to using SQL CLR assemblies at all.  But even then, there are a number of useful thinks you can do with a CLR assembly that may tempt you to change your mind.

My point is this:  .NET CLR assemblies in MSSQL can be misused, and may not be the right tool for every environment or every problem.  At the same time, .NET CLR assemblies are incredibly useful, and when used appropriately, can add a great deal of agility to your MSSQL-based applications and environments.

This project provides you with a simple way to create and deploy .NET CLR assemblies.  If you aren't interested in using SQL in this way than just move along:  there's nothing much of interest for you here.

I say this because over the years I have received almost hostile reactions from people when I have discussed uses for extending MSSQL with COM or .NET assemblies.  I'm not interested in the "You shouldn't do that in SQL" kinds of objections:  you are welcome to your own opinions, but I feel no need and have no interest in either defending my opinions or trying to change yours.

Finally, I think one root to many objections about SQL SLR have to do with complexity and security implications.  This SQLCLRBuilder helps mitigate these issues.  In other words, if you are using .NET CLR assemblies with SQL, SQLCLRBuilder will help you do this with less effort, and with greater consisency an dlower risk.