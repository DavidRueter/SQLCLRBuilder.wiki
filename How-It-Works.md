SQLCLR Builder is really just a single stored procedure (spsysBuildCLRAssembly) that does most of the work, and an additional stored procedure for each assembly you want to build that contains the C# source code (such as spsysBuildCLR_GetHTTP).

You can create, modify, or use existing spsysBuildCLR_xxx procedures to add CLR assemblies to your database.  One such procedure used as an example her is spsysBuildCLR_GetHTTP.  But the point is that you can use this approach for ANY CLR assembly you need in your database.

**Example**
The stored procedure spsysBuildCLR_GetHTTP implements a CLR assembly that provides the ability to make HTTP REST calls from within T-SQL.  The C# source code is stored in spsysBuildCLR_GetHTTP as a string literal.  When executed, the stored procedure spsysBuildCLR_GetHTTP builds the #C source into a .DLL, signs the .DLL, creates an asymmetric key based on the DLL's signature, creates a login based on the assymetric key, creates the SQL wrapper stored procedures or functions (using T-SQL source that is also stored in string literals), and then cleans up after itself by deleting the .DLL and any temporary files used.

After execution of spsysBuildCLR_GetHTTP, you have a new SQL stored procedure (sputilGetHTTP_CLR) that you can call to make HTTP requests and retrieve the responses.  For example:

    DECLARE @Buf varbinary(MAX)
    DECLARE @ErrorMsg nvarchar(MAX)

    EXEC opsstream.sputilGetHTTP_CLR
      @URL = 'http://www.google.com',
      @Cookies = NULL,
      @DataToSend = NULL,
      @ResponseBinary = @Buf OUTPUT,
      @ErrorMsg = @ErrorMsg OUTPUT
      
    IF @ErrorMsg IS NOT NULL BEGIN
      PRINT 'An Error occured: ' + @ErrorMsg
    END

    PRINT CAST(@Buf AS varchar(MAX))