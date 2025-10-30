[📋 Table of Contents](../toc.md)

---

# usysparm

Call a Proc function and return its value. 

long usysparm (short code, unsigned char* buffer, short dummy);

## Parameters

  * codenumeric code identifying the Proc function. See the table below.

  * bufferparameter for the Proc function, if it has one. On return, buffer contains the string return value of the Proc function, if this is a Proc function that returns a string value (see the table below). 

  * dummyobsolete and not used. Always supply the value zero.

## Return Values

Table 1. Values Returned by usysparm. Value |  Meaning  
---|---  
>0  |  The return value of the numeric Proc function  
0  |  For a numeric function, the return value of the function. For a string function, zero indicates success; the value returned by the function is in Buffer.   
-1  |  An error occurred. Common causes depend on the function code used:

  * 1001-2000 No current component
  * 2001-3000 No current component, or entity not found in current component
  * 3001-3999 No current component, or field not found in current component

## Use

Library yrtl

## Description

usysparm calls the Proc function requested by code and returns its value, either in the return value (for numeric or boolean functions), or in buffer (for string functions). 

Note the following dual function of the buffer parameter: 

  * On calling, buffer can contain the additional parameter for the Proc function, if it has any (typically a field or entity name). It is important that you _always_ initialize this buffer before calling. If you do not want to pass a specific value, set it to the empty string.

  * On return, buffer will contain the result of the Proc function, if this function is a string function, and a zero return code if it was successfully called.

As a general rule, the arguments required for usysparm (such as entity and field names) should be given in uppercase. 

## Proc Functions Accessible Via usysparm

The following table lists the Proc functions, in alphabetical order, that can be used with usysparm:

Table 2. Functions Accessible via usysparm (Alphabetic) Function  |  Code  |  Input  |  Returned value in  |  Can be set  by usetparm?  
---|---|---|---|---  
$applname |  0  |  |  Buffer |  No  
$batch |  18  |  |  Return code  |  Yes  
$char |  1  |  |  Return code  |  No  
$check |  4004  |  |  Return code  |  No  
$componentname |  7003  |  {InstanceName}  |  Buffer |  No  
$componenttype |  7002  |  {InstanceName}  |  Buffer |  No  
$curline |  4005  |  |  Return code  |  No  
$curocc |  2006  |  {Entity}  |  Return code  |  No  
$curhits |  2011  |  {Entity}  |  Return code  |  No  
$curkey |  2026  |  |  Return code  |  No  
$curword |  4006  |  |  Return code  |  No  
$dataerrorcontext |  4007  |  |  Buffer |  No  
$dberror |  8  |  |  Return code  |  No  
$dberrortext |  55 |  |  Buffer |  No  
$dbocc |  2005  |  {Entity}  |  Return code  |  No  
$detachedinstances |  30  |  |  Buffer |  No  
$direction |  7  |  |  Return code  |  No  
$disable |  4003  |  |  Return code  |  Yes  
$display |  10  |  |  Buffer |  No  
$empty |  2013  |  {Entity | Frame}  |  Return code  |  No  
$entname |  2000  |  {Entity}  |  Buffer |  No  
$error |  9  |  |  Buffer |  No  
$fieldcheck |  3003  |  {Field{.Entity}}  |  Return code  |  Yes  
$fieldendmod |  3004  |  |  Return code  |  No  
$fieldindb |  3012  |  {Field{.Entity}}  |  Return code  |  No  
$fieldmod |  3001  |  {Field{.Entity}}  |  Return code  |  No  
$fieldname |  3000  |  {Field{.Entity}}  |  Buffer |  No  
$fieldprofile |  3002  |  {Field{.Entity}}  |  Return code  |  No  
$fieldproperties |  3011  |  {Field{.Entity}}  |  Buffer |  Yes  
$fieldvalrep |  3010  |  {Field{.Entity}}  |  Buffer |  Yes  
$foreign |  2015  |  {Entity}  |  Return code  |  No  
$formdb |  1003  |  |  Return code  |  No  
$formdbmod |  1005  |  |  Return code  |  No  
$formfocus |  28  |  |  Buffer |  No  
$formmod |  1001  |  |  Return code  |  Yes  
$formmodality |  7008  |  {InstanceName}  |  Return code  |  No  
$formname |  1000  |  |  Buffer |  No  
$formtitle |  1006  |  |  Buffer |  Yes  
$framedepth |  2014  |  {Frame}  |  Return code  |  No  
$gui |  19  |  |  Buffer |  No  
$hide |  4002  |  |  Return code  |  Yes  
$hits |  2003  |  {Entity}  |  Return code  |  No  
$instancechildren |  7000  |  {InstanceName}  |  Buffer |  No  
$instancedb |  7006  |  |  Return code  |  No  
$instancedbmod |  7007  |  |  Return code  |  No  
$instancemod |  7005  |  |  Return code  |  Yes  
$InstanceName |  7004  |  |  Buffer |  No  
$instanceparent |  7001  |  {InstanceName}  |  Buffer |  No  
$instancepath |  7011  |  {InstanceName}  |  Buffer |  No  
$instancevalidation |  7010  |  {InstanceName}  |  Return code  |  No  
$ioprint |  3  |  |  Return code  |  Yes  
$keyboard |  4  |  |  Buffer |  Yes  
$language |  6  |  |  Buffer |  Yes  
$lines |  16  |  |  Return code  |  No  
$msgdata |  26  |  |  Buffer |  No  
$msgdst |  24  |  |  Buffer |  No  
$msgid |  25  |  |  Buffer |  No  
$msginfo |  8001  |  {topic}  |  Buffer |  No  
$msgsrc |  23  |  |  Buffer |  No  
$next |  3006  |  Field{.Entity}  |  Buffer |  No  
$nmforms |  27  |  |  Buffer |  No  
$occcheck |  2010  |  {Entity}  |  Return code  |  Yes  
$occdbmod |  2023  |  {Entity}  |  Return code  |  No  
$occdel |  2002  |  {Entity}  |  Return code  |  No  
$occdepth |  2012  |  {Entity}  |  Return code  |  No  
$occmod |  2001  |  {Entity}  |  Return code  |  No  
$occvalidation |  2020  |  {Entity}  |  Return code  |  No  
$oprsys |  13  |  |  Buffer |  No  
$outer |  2016  |  |  Buffer |  No  
$page |  15  |  |  Return code  |  No  
$paintedocc |  2017  |  {Entity}  |  Return code  |  No  
$password |  4001  |  Path |  Buffer |  No  
$previous |  3005  |  Field{.Entity}  |  Buffer |  No  
$printing |  14  |  |  Return code  |  No  
$procerror |  34  |  |  Return code  |  No  
$procerrorcontext |  33  |  |  Buffer |  No  
$prompt |  1004  |  |  Buffer |  Yes  
$properties |  3009  |  Field{.Entity}}  |  Buffer |  Yes  
$putmess |  21  |  |  Buffer |  No  
$relation |  3007  |  {Field{.Entity}}  |  Buffer |  No  
$rettype |  1002  |  |  Return code  |  No  
$runmode |  1007  |  |  Return code  |  No  
$secureprotocol |  32  |  |  Buffer |  No  
$storetype |  2004  |  {Entity}  |  Return code  |  No  
$textexist |  8000  |  Msgid |  Return code  |  No  
$totdbocc |  2008  |  {Entity}  |  Return code  |  No  
$totkeys |  2025  |  {Entity}  |  Return code  |  No  
$totlines |  17  |  |  Return code  |  No  
$totocc |  2009  |  {Entity}  |  Return code  |  No  
$user |  4000  |  {Path}  |  Buffer |  No  
$valrep |  3008  |  {Field{.Entity}}  |  Buffer |  Yes  
$variation |  5  |  |  Buffer |  Yes  
$web |  29  |  |  Buffer |  No  
  
The following table shows the list of functions sorted numerically by code; this can be useful if you are maintaining existing programs: 

Table 3. Functions Accessible via usysparm (Numerical by Code) Code  |  Function  |  Code  |  Function  |  Code  |  Function   
---|---|---|---|---|---  
0  |  $applname |  2000  |  $entname |  4000  |  $user  
1  |  $char |  2001  |  $occmod |  4001  |  $password  
3  |  $ioprint |  2002  |  $occdel |  4002  |  $hide  
4  |  $keyboard |  2003  |  $hits |  4003  |  $disable  
5  |  $variation |  2004  |  $storetype |  4004  |  $check  
6  |  $language |  2005  |  $dbocc |  4005  |  $curline  
7  |  $direction |  2006  |  $curocc |  4006  |  $curword  
8  |  $dberror |  2008  |  $totdbocc |  4007  |  $dataerrorcontext  
9  |  $error |  2009  |  $totocc |  |    
10  |  $display |  2010  |  $occcheck |  7000  |  $instancechildren  
13  |  $oprsys |  2011  |  $curhits |  7001  |  $instanceparent  
14  |  $printing |  2012  |  $occdepth |  7002  |  $componenttype  
15  |  $page |  2013  |  $empty |  7003  |  $componentname  
16  |  $lines |  2014  |  $framedepth |  7004  |  $instancename  
17  |  $totlines |  2015  |  $foreign |  7005  |  $instancemod  
18  |  $batch |  2016  |  $outer |  7006  |  $instancedb  
19  |  $gui |  2017  |  $paintedocc |  7007  |  $instancedbmod  
21  |  $putmess |  2020  |  $occvalidation |  7008  |  $formmodality  
23  |  $msgsrc |  2022  |  $keymod |  7010  |  $instancevalidation  
24  |  $msgdst |  2023  |  $occdbmod |  7011  |  $instancepath  
25  |  $msgid |  2025  |  $totkeys |  |    
26  |  $msgdata |  2026  |  $curkey |  8000  |  $textexist  
27  |  $nmforms |  |  |  8001  |  $msginfo  
28  |  $formfocus |  3000  |  $fieldname |  |    
29  |  $web |  3001  |  $fieldmod |  |    
30  |  $detachedinstances |  3002  |  $fieldprofile |  |    
32  |  $secureprotocol |  3003  |  $fieldcheck |  |    
33  |  $procerrorcontext |  3004  |  $fieldendmod |  |    
34  |  $procerror |  3005  |  $previous |  |    
55 |  $dberrortext |  3006  |  $next |  |    
 |  |  3007  |  $relation |  |    
1000  |  $formname |  3008  |  $valrep |  |    
1001  |  $formmod |  3009  |  $properties |  |    
1002  |  $rettype |  3010  |  $fieldvalrep |  |    
1003  |  $formdb |  3011  |  $fieldproperties |  |    
1004  |  $prompt |  3012  |  $fieldindb |  |    
1005  |  $formdbmod |  |  |  |    
1006  |  $formtitle |  |  |  |    
1007  |  $runmode |  |  |  |    
  
For more information, see [Proc: Functions](Proc_functions_IS.md).

The following routine can be used to append an asterisk to the form title when a modification is made in the form, or to remove this asterisk when the modification status is reset. This is similar to what many Windows editing-type programs do. The code uses usysparm to query the form title, and usetparm to change it if necessary. 

     #include <h3gl.h>
    
    EXPORT void SetModified (int modified)
    {
    char title[200];
    int len, hasstar;
    
    *title = 0;
    usysparm(1006,title,0); /* Get form title */
    len = strlen(title);
    
    hasstar = ( len > 0 && title[len-1] == '*' );
    
    if ( modified )
    {
    if ( ! hasstar )
    {
    title[len] = '*';
    title[len+1] = 0;
    usetparm(1006,title,0); /* Set new form title */
    }
    }
    else
    {
    if ( hasstar )
    {
    title[len-1] = 0;
    usetparm(1006,title,0); /* Set new form title */
    
    }
    }
    }

**Related Information**  

[usetparm](USETPARM.md "Set the value of a Proc function.")