[📋 Table of Contents](../toc.md)

---

# Using Uniface Authentication

To use Unifaces authentication method:

  1. In the servlet specification, add the AUTHORIZATION parameter, for example,
         
         <servlet>    
            <servlet-name>      
               wrd
             
            <init-param>          
               <param-name>AUTHORIZATION</param-name>          
               <param-value>Realm</param-value>
            </init-param>
         </servlet>

If the Web server is Tomcat, the servlet specification is in web.xml.

With this setting, a logon box is displayed for each first access of a server page by a particular user. The user name and password are available for the duration of the whole session. You can use $user and $password to access them.

To validate the user name and password, you need to add Proc code in the server page, or in the startup shell of the application server. The following steps give an example of how to check users information in the startup shell. 

  2. Define a startup shell for the Uniface Server, for example, webasv.

  3. In the Pre Request trigger of webasv, check the user name and the password, for example:
         
         if($user !="correct-user" | $password != "password-for-the-correct-user")   
            return (-21)
         endif

The correct-user and the password-for-the-correct-user are only for the demonstration purpose.

  4. Compile the startup shell.

  5. Edit the assignment file of the Web application server to use the startup shell.

Classic deployment: In wasv.asn, redirect the usys:userver.aps to the location of the compiled startup shell, for example:
         
         usys:userver.aps        usys:..\project\aps\webasv.aps

Standardized deployment: Add the shell to an archive. In wasv.asn, list the startup shell higher in the search path than userver.aps.
         
         [RESOURCES]			
           c:\MyCompany\aps\webasv.aps
           c:\MyCOmpany\webapp.uar
           c:\MyCompany\webapp@usa.uar
           c:\MyCompany\aps\userver.aps

**Related Information**  

[AUTHORIZATION](AUTHORIZATION.md "Instructs the WRD that user authorization is required.")

web.xml