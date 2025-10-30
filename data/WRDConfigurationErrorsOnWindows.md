[📋 Table of Contents](../toc.md)

---

# Uniface WRD Configuration Errors on Microsoft Windows

When configuring the Uniface Web Request Dispatcher (WRD), you may encounter error situations.

![Note icon](../images/note_icon.gif)Note:  In the following tables, URouter refers to the Uniface Router, UServer to the Uniface Server, and WRD to the Uniface Web Request Dispatcher.

Table 1. WRD Configuration ErrorsGeneral Remedy Situation  |  Resolution   
---|---  
A problem persists after you have tried all possible solutions.  |  Close (all) running browsers and try again.  Close and restart all relevant Services (WWW publishing service, J2EE web server (such as Tomcat), URouter) and try again.  Reboot PC and try again.   
  
Table 2. WRD Configuration ErrorsServer Pages are not Displayed Correctly Symptom in browser  |  Possible cause  |  Resolution   
---|---|---  
Page has not refreshed, or appears to have not refreshed.  |  Page in cache.  |  Select Ctrl+F5 (Ctrl+Refresh).   
Server Page not (correctly) compiled.  |  Compile the Server Page and check whether errors occur.   
Server Page not loaded by UServer.  |  In the [SETTINGS] section in the Server assignment file, set $TEST_MODE_COMPONENTS. For more information, see [$TEST_MODE_COMPONENTS](TESTMODE_COMPONENTS.md "Allow the most recently compiled component to be instantiated in a running application.").  
|   
Parts of the page, such as styles and images, are not displayed.  |  Relative paths used in the skeletons (for example, ../css /applic.css) cannot be translated into absolute paths.  |  Check whether virtual directory specified in WWW publishing service is identical to path specified in WEBAPPURL setting in URD Servlet Alias.   
Control(s) are not displayed when the page is submitted after a button is pressed.  |  Non-database fields have an initial value.  |  Set characteristic of field to Boilerplate.   
Extra occurrence is displayed in browser after pressing button.  |  Server Page is intended to display one occurrence, but synchronization results in extra occurrence.  |  Change Behavior in Component Properties to Record. For more information, see [Behavior](FTYP_ComponentBehavior.md "Behavior characteristics of the current component.").   
  
Table 3. WRD Configuration ErrorsBrowser Displays a Red Page Symptom in Browser  |  Possible Cause  |  Resolution   
---|---|---  
Attention  An error occurred which prevented the execution of your request.  Error details:  300 URD_MW_ERROR Middleware: UV8 Error# : -24  |  userver.exe cannot be started  Error -24, NETERR_START_SERVER, returned if URouter could not create a UServer process, for example, because the executable was not found.  |  Specify correct location for UServer in the urouter.asn file.  Stop URouter via Services.  Start URouter via Services.   
Attention  An error occurred which prevented the execution of your request.  Error details:  300 URD_MW_ERROR Middleware: UV8 Error# : -25  |  Server assignment file cannot be found.  |  Check the UST entry for UServer in the [SERVERS] section of urouter.asn. For example,  myust = d:\u8\bin\userver.exe /asn = userver.asn /dir = d:\u8\Project\web.  Also check whether the specified UST assignment file exists in the /adm directory, or in the directory specified in the /dir switch.  Stop URouter via Services.  Start URouter via Services.   
Attention An error occurred which prevented the execution of your request.  Error details:  300 URD_MW_ERROR Middleware: UV8 Error# : Failure in the connection to the Uniface Application Server Error Text : Cannot connect to the Uniface process on the remote address/port. Error ID : Number |  URouter is not running.  |  Start URouter via Services.  Check the web server log files for the precise error.  
Attention  An error occurred which prevented the execution of your request.  Error details:  103 URD_NO_NEW_APP Server: A new application could not be established.  |  No module in MIDDLEWARE string, for example, servlet.wrong.args= MIDDLEWARE=c1284| ... For more information, see [MIDDLEWARE](MIDDLEWARE.md "Specifies the middleware module to use and the path to a Uniface Server host."). |  Specify MIDDLEWARE=UV8:c1284| ...  Stop and restart the web server (for example, Tomcat).  Try Server Page again.   
Attention  An error occurred which prevented the execution of your request.  Error details:  212 URD_PROVIDE_AUTH User-name and password were not provided.  |  On Logon screen, Cancel button is pressed with empty username and password.  |  Specify username.   
Attention  An error occurred which prevented the execution of your request.  Error details:  213 URD_ACCESS_DENIED Access denied.  |  Pre Request trigger or Get State trigger returns $status=-21 when, for example, the wrong password is provided. With Internet Explorer you get Page 213, and Netscape gives a dialog box to redisplay logon form (see CPT 13968). The WRD should redisplay logon form when $status=-21 is returned by UServer.  |  Specify correct username and password.   
Attention  An error occurred which prevented the execution of your request.  Error details:  100 URD_NO_FORMNAME Server: The name of the Webform has not been specified.  |  URL entered without a Server Page name.  |  Enter URL with Server Page name.   
  
Table 4. WRD Configuration ErrorsErrors Reported in Browser Symptom in Browser  |  Possible cause  |  Resolution   
---|---|---  
The requested URL could not be retrieved.  Connection Failed.  The system returned:  (61) Connection refused.  The remote host or network may be down. Please try the request again.  |  WWW Publishing Service is not running.  |  Start WWW Publishing Service via Services.   
Error during execution of HTTP request.  Result: Status: -50  |  URL entered with incorrect Server Page name  |  Enter correct URL, for example, .../wrd/ServerPageName  
The UST specified in the MIDDLEWARE setting of the URD Servlet Alias does not match with an entry in the [SERVERS] section of urouter.asn.  |  Update web.xml and/or urouter.asn.  For example, in web.xml set MIDDLEWARE=UV8:localhost| CWEU-USERS\cwnl-user1| password|myust.  In urouter.asn: [SERVERS] section, set myust = d:\Uniface\common\bin\userver.exe /asn = userver.asn /dir = d:\Uniface\project\web.   
Database not started (properly). The Uniface Server reports: Logon (SLE:shmem V8WASV:|webuser|***) failed with status -1, Error occurred. |  Start the database using correct ID, user, and password.   
Uniface Router cannot find UnifaceInstallDir\common\adm\urouter.asn. The urouter.log is not generated/updated.  |  Put urouter.asn in UnifaceInstallDir\common\adm  
Error during execution of HTTP request.  Result:  Status: -1105  |  The URL is not correct, for example:  |  Enter correct URL, for example, .../wrd/ServerPagename  
Error during execution of HTTP request.  Result:  Status: -250  |  External layout (.hts) not generated.  The Uniface Server log file reports:  6492 - Cannot open the HTML skeleton file. 6498 - Error in HTML skeleton file.  |  In Component Editor Preferences, select Server Page Layout as .hts file and recompile the server page.   
HTTP Error 401  401.1 Unauthorized: Logon Failed.  |  Improper Anonymous User Account.  |  Start Internet Service Manager, and open the Properties window of the item Default Web Site. Select the tab Directory Security, and click Edit for Anonymous Access and Authentication Control. Click Edit for Allow Anonymous Access. The username should start with IUSR_ (check list of available users). Enable Automatic Password Synchronization should be selected.   
HTTP Error 401  401.2 Unauthorized: Logon Failed due to server configuration.  |  Improper Authentication Method set in JRun.  |  Start Internet Service Manager, and open the Properties window of the item Default Web Site. Select the tab Directory Security, and click Edit for Anonymous Access and Authentication Control. Only the Allow Anonymous Access check box should be selected.   
You are not authorized to view this page.  HTTP Error 403 - Forbidden Internet Explorer.  |  You did not enter the complete URL (for example, ).  |  Specify the complete URL, for example,   
You are not authorized to view this page.  HTTP Error 403.2 - Forbidden: Read Access Forbidden.  |  You do not have the proper rights on the SCRIPTS directory (where the jrun.dll is located).  |  Start the Internet Service Manager, and expand the node Default Web Site. Go to the Scripts Virtual Directory and click Permissions in the Property Page. The Execute permission check box should be selected.   
The page cannot be found.  HTTP 404 - File not found Internet Explorer.  |  Using URL without /run if the USERUNPREFIX is servlet setting is true; for example,  |  Enter URL with /run before /ServerPageName  
Using incorrect servlet, for example,  or  |  Enter URL with correct servlet specification.   
HTTP Error 404  404 Not found  The Web server cannot find the file or script you asked for. Please check the URL to ensure that the path is correct.  |  Invalid WEBAPURL specified.  When style sheets are used, the URL to the style sheet is displayed in the location box.  In Internet Explorer, you do not get an error.  |  Specify correct WEBAPPURL for servlet alias. Stop and restart JRun.  Try Server Page again.   
Attention  An error occurred which prevented the execution of your request.  Error details:  Middleware: UV8 Error# : Failure in the connection to the Uniface Application Server. .  Error Text : Cannot connect to the Uniface process on the remote address/port. Error ID : Number |  Directory with error pages cannot be found.  |  Enter proper directory name in ERRORDIR setting of the URD Servlet Alias.  Check the web server log files for the precise error.  
  
Table 5. WRD Configuration ErrorsBrowser Displays Page with HTTP 500 - Internal server error Possible cause  |  Resolution   
---|---  
Wrong jar file is used. Report in error.log file for example, "No middleware module found".  |  Use the latest wrd*.jar file (for example, for V8.2.02, use wrd2014.jar). In JRun, specify in JavaClassPath, with correct location.  Stop and restart JRun.  Try Server Page again. If error page is still displayed, try another Server Page or enter a few spaces after the Server Page name and press Enter. If this succeeds, try the previous Server Page.   
wrd20xx.jar is not in the correct location, specified in JRun.  |  JRun .log file has not reported this error. Put the .jar file in correct location, or specify correct location in JRun JavaClassPath.  Stop and restart JRun.  Try Server Page again. If error page is still displayed, try another Server Page or enter a few spaces after the Server Page name and then press Enter. If this succeeds, try the previous Server Page.   
The string UV7 in the MIDDLEWARE setting or the URD Servlet Alias is incorrect.  error.log file reports, for example, "Couldnt connect to application server: The Uniface Application Server cannot be started due to wrong logon information specified in the MIDDLEWARE setting."  |  Specify correct UV8 string.  Stop and restart JRun.  Try Server Page again.   
No module in MIDDLEWARE string, for example, servlet.wrong.args= MIDDLEWARE=c1284| ...  The error.log file reports (getServlet "wrong") javax.servlet. ServletException: No middleware module found.  |  Specify MIDDLEWARE=UV8:c1284| ...  Stop and restart JRun.  Try Server Page again.   
The string localhost in the MIDDLEWARE setting or the URD Servlet Alias is incorrect.  The error.log file reports, for example, "Couldnt connect to application server: Invalid host specified in the MIDDLEWARE setting. The system returned: "invalid host name"".  |  Specify correct localhost string.  Stop and restart JRun.  Try Server Page again.   
The username in the MIDDLEWARE setting of the URD Servlet Alias is incorrect. error.log file reports, for example, "Couldnt connect to application server: Cannot connect to the Uniface process on the remote address/port. The system returned: "Bad connection parameters"".  |  Specify correct username and password.  Stop and restart JRun.  Try Server Page again.   
The RESOURCEDIR setting of the URD Servlet Alias is not set. error.log file reports, for example, No resource directory set.  |  Specify correct RESOURCEDIR for servlet alias.  Stop and restart JRun.  Try Server Page again.   
The ERRORDIR setting of the URD Servlet Alias is not set. error.log file reports, for example, No error directory set.  |  Specify correct ERRORDIR for servlet alias.  Stop and restart JRun.  Try Server Page again.   
The WEBAPPURL setting of the URD Servlet Alias is not set. error.log file reports, for example, No web application URL set.  |  Specify correct WEBAPPURL for servlet alias.  Stop and restart JRun.  Try Server page again.   
The classname com.compuware. uniface.urd.URDServlet has not been correctly defined in the Servlet Aliases setting.  |  Specify correct definition in the Servlet Aliases setting.  Stop and restart JRun.  Try Server Page again.   
The URD servlet is not defined as an Alias.  |  Specify URD servlet as a Servlet Alias.  Stop and restart JRun.  Try Server Page again.   
The username in the MIDDLEWARE setting of the URD Servlet Alias is not present and one symbol |. error.log file reports, for example, Couldnt connect to application server: Invalid format of the MIDDLEWARE setting".  |  Specify correct username and password in Middleware string in the format UV8:Hostname+Portnumber|Username| Password|UST.  Stop and restart JRun.  Try Server Page again.   
RESOURCETIMEOUT value is 0 or negative. error.log file reports, for example, (getServlet "wrong") javax.servlet.ServletException: The value of setting RESOURCETIMEOUT is invalid.  |  Specify a valid RESOURCETIMEOUT value > 0 or remove setting and use default value for servlet.  Stop and restart JRun.  Try Server Page again.   
The RESOURCEDIR setting of the URD Servlet Alias is set to a non-existing directory. error.log file reports, for example, (getServlet "wrong") javax.servlet.ServletException: Given resource directory does not exist.  |  Specify correct RESOURCEDIR pointing to existing correct location for servlet alias.  Stop and restart JRun.  Try Server Page again.   
  
Table 6. WRD Configuration ErrorsOther Problems When Using Browser Symptom in browser  |  Possible cause  |  Resolution   
---|---|---  
Enter Network Password dialog pops up when opening a Web page.  The dialog also indicates:  Realm RealmName.  |  Incorrect Authentication Method set in JRun.  |  Start Internet Service Manager and open Properties window of the item Default Web Site. Select the tab Directory Security. Click Edit for Anonymous Access and Authentication Control. Only the Allow Anonymous Access check box should be selected.   
AUTHORIZATION is set to RealmName in the servlet properties of the URD servlet.  |  Remove the AUTHORIZATION servlet property of the URD servlet.   
Image on Server Page is not displayed in picture control.  With view source of HTML page, a line appears such as <IMG SRC="_GET_RESOURCE _?RESOURCENAME= error!!!">.  |  The RESOURCEDIR setting of the URD Servlet Alias is not set to the correct location, for example c:\webapps\wasvwww \resources is set while c:\webapps\wasvwww \resource exists.  |  Specify correct match between RESOURCEDIR and the resources directory.   
  
Table 7. WRD Configuration Errors Reported via $procerror Value  |  Error constant  |  Meaning   
---|---|---  
-16  |  <UNETERR_UNKNOWN> |  Network error.   
-17  |  <UNETERR_PIPE_BROKEN> |  Connection lost.   
-18  |  <UNETERR_CONNECT> |  Application failed to connect to the URouter, or failed to start an exclusive UServer.   
-19  |  <UNETERR_FATAL> |  UServer exited with fatal error.   
-20  |  <UNETERR_MAX_CLIENTS> |  URouter could not accept new client, $MAX_CLIENTS exceeded. For more information, see [$MAX_CLIENTS](MAXCLIENTS.md "Specify the maximum number of clients that the Uniface Router can accept for a shared Uniface Server.").  
-21  |  <UNETERR_LOGON_ERROR> |  Network logon error.   
-22  |  <UNETERR_NO_REGISTRATION> |  Application failed to register with the URouter.   
-23  |  <UNETERR_DOUBLE_UST> |  Registration with URouter specified UST that is already in use.   
-24  |  <UNETERR_START_SERVER> |  URouter could not start UServer process (executable not found).   
-25  |  <UNETERR_SERVER_GONE> |  URouter could not route request to specific Server process.   
  
Table 8. WRD Configuration errorsError HTTP Request Forms Error  |  Symptom   
---|---  
Non existing Server Page NONEXISTFRM, or wasv.asn file not found | 

     Error during execution of HTTP request
    Execution started at 09:10:28 
    
    Request:
    Input: SrvCfg:COMP=nonexistfrm
    .....
    Usercontext: Component:nonexistfrm
    Operation:
    Result:
    Status : -50 ProcerrorContext:ERROR=-50_MNEM=_DESCRIPTION=Signature
    not found_COMPONENT=USYSHTTP_PROCNAME=UWEBEXEC_TRIGGER=OPER_LINE=104_ADDITIONAL=
    COMPONENTNAME=nonexistfrm__INSTANCENAME=nonexistfrm
    
    Execution ended at 09:10:29

Compiled Server Page (*.usp) not found.  | 

     Error during execution of HTTP request
    Execution started at 14:06:54 
    
    Request:
    Input: SrvCfg:COMP=new_notcompil
    Usercontext: Component:new_notcompil Operation:
    
    Result:
    Status : -58 ProcerrorContext:ERROR=-58_MNEM=_DESCRIPTION=Component
    not found_COMPONENT=USYSHTTP_PROCNAME=UWEBEXEC_TRIGGER=OPER_LINE=104_ADDITIONAL
    =COMPONENTNAME=new_notcompil__INSTANCENAME=new_notcompil
    
    Execution ended at 14:06:54

Non-existing operation in Server Page FORMSTART.nonexistoper  | 

    Error during execution of HTTP request
    Execution started at 09:13:21 
    
    Request:
    Input: SrvCfg:OPERATION=nonexistoper
    ..... 
    Usercontext: Component:FORMSTART Operation:nonexistoper
    
    Result:
    Status : -59 ProcerrorContext:ERROR=-59_MNEM=_DESCRIPTION=No definition found 
    for operation_COMPONENT=USYSHTTP_PROCNAME=UWEBEXEC_TRIGGER=
    OPER_LINE=112_ADDITIONAL=INSTANCENAME=FORMSTART__OPERATIONNAME=NONEXISTOPER
    
    Execution ended at09:13:22

Skeleton file persontab.hts does not exist.  | 

     Error during execution of HTTP request 
    Execution started at 12:56:37 
    
    Request:
    Input: SrvCfg:COMP=persontab..
    Usercontext: Component:PERSONTAB Operation:

    Result:
    Status : -250 ProcerrorContext:
    Execution ended at 12:56:37  
  
|  Status -250 is $status value of webgen and text should be skeleton file not found or is incorrect.  The log file of UServer reports: 

    6492 - Cannot open the HTML skeleton file.
    6498 - Error in HTML skeleton file.

Get State trigger returns $status < 0 (for example retrieve of invalid entity data) not equal to -21  | 

     Error during execution of HTTP request
    Execution started at 09:19:59
    
    Request:
    Input: SrvCfg:COMP=intstate3 .....
    Usercontext: Component:INTSTATE3 Operation:
    
    Result:
    Status : -71 ProcerrorContext:ERROR=-71_MNEM=_DESCRIPTION=Error
    in Getting State_COMPONENT=USYSHTTP_PROCNAME=UWEBEXEC_TRIGGER=OPER_LINE=
    110_ADDITIONAL=INSTANCENAME=INTSTATE3__OPERATIONNAME=EXEC
    
    Execution ended at 09:19:59

After /run/, ServerPageName appcontext7205/xxx/yyy is entered in URL.  | 

     Error during execution of HTTP request
    Execution started at 11:34:19 
    
    Request:
    Input: SrvCfg:COMP=appcontext7205/xxx/yy_SESSION=972639257082333493
    Usercontext: Component:appcontext7205/xxx/yy Operation:
    
    Result:
    Status : -1105 ProcerrorContext:ERROR=-1105_MNEM=_DESCRIPTION=Instance not valid
    _COMPONENT=USYSHTTP_PROCNAME=UWEBEXEC_TRIGGER=OPER_LINE=104_ADDITIONAL=
    COMPONENTNAME=appcontext7205/xxx/yy__INSTANCENAME=appcontext7205/xxx/yy
    
    Execution ended at 11:34:19