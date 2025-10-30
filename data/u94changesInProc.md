[📋 Table of Contents](../toc.md)

---

# Uniface 9.4: Changes in Proc

New Proc instructions have been added and existing Proc has been enhanced. 

Table 1. New Proc Statements Proc instruction |  Description  
---|---  
[callfieldtrigger](calltrigger.md "Explicitly calls a Detail, Help, Menu, or an extended trigger on a field.") |  Explicitly call the named trigger (Detail, Help, Menu, or extended trigger) for the specified field.  
[reconnect](reconnect.md "Reconnect data loaded from a disconnected record set \(XML, JSON, or Struct\) with the occurrences in a database or component.") |  Reconnect data loaded from an XML or JSON stream with the occurrences in a database or component.   
[scope](scope.md "Declares the scope block, which specifies the data that is to be included in a DSP request-response exchange.")/endscope |  Define a scope block that specifies the data to be included in a DSP request-response exchange  
[web](web.md "Determines whether the trigger or operation in which the web keyword is used can be called from a web browser in a dynamic request-response exchange.") |  Determine whether the DSP trigger or operation in which this statement is declared, can be fired from the web browser.  
webdefinitions |  Use the current component to load channels in the $webinfo("definitions") channel.   
webload |  Load data from a JSON stream into a component.   
webmessage |  Display a message in a dialog box in the browser.  
websave |  Create a JSON stream from the data in a component and put it into the $webinfo("data") channel.   
weblayout |  Retrieve the layout of the server page component and make it available in the $webinfo("layout") channel.   
websetocc |  Get a list of entity name and occurrence id from httprequestparams channel of $webinfo, and set the current occurrence according this list.   
#entry |  Insert global Proc entry. At runtime it is compiled into local Proc.   
  
Table 2. New Proc Functions Proc instruction |  Description  
---|---  
[$cellinfo](cellinfo.md "Get an associative list with the dimensions of a character cell in pixels.") |  Get an associative list with the dimensions of a character cell in pixels. The dimensions are determined by the font0 setting in the [SCREEN] section of usys.ini.  
[$encode](encode.md "Encrypt data, sign messages with digital signatures, or convert data from one encoding scheme to another.") |  Encode or encrypt data using a variety of algorithms including hash functions, block ciphers, Base64, and others.  
[$dberrortext](dberrortext.md "Return the text of an error reported by the DBMS.") |  Return the message string associated with the DBMS or network error returned by $dberror  
[$decode](decode.md "Decrypt or decode data, or verify a message by means of a digital signature.") |  Decode or decrypt data using a variety of algorithms including block ciphers, Base64, and others.  
[$nlscase](nlscase.md "Return the current value of the NLS case setting, or set it to a new value to apply or ignore locale-based case conversion rules.") |  Set or get the setting that controls the default case switching rules of $uppercase and $lowercase  
[$nlsformat](nlsformat.md "Set or return the current NLS format value, which determines how locale-sensitive data is displayed.") |  Set or get the setting that controls the default formatting of numeric, floating point, date, time, and datetime data  
[$nlsinternaltime](nlsinternaltime.md "Specify whether to use Coordinated Universal Time \(UTC+00:00\) as the internal time zone.") |  Set or get the setting that controls the default internal time and display behavior.   
[$nlslocale](nlslocale.md "Set or return the current locale \(language and country\), or locale setting.") |  Set or get the setting that determines the default locale (country and region) and controls whether locale-related rules are applied when displaying, sorting, and parsing numeric, floating point, date, time, and datetime data  
[$nlslocalelist](nlslocalelist.md "Return a list of valid locales or the system locale.") |  Returns a list of available locales  
[$nlssortorder](nlssortorder.md "Set or return the current sequencing rules to apply when sorting strings in entities and lists, or reading occurrences from the hitlist.") |  Set or get the setting that determines Uniface's default sort behavior  
[$nlstimezone](nlstimezone.md "Return the current external time zone setting, or set it to a new value.") |  Sets or gets the setting that defines the default time zone and controls the data returned by $clock, $date, and $datim  
[$nlstimezonelist](nlstimezonelist.md "Returns a list of time zones.") |  Returns a list of available time zones  
[$rscan](rscan.md "Find a substring within a string, starting from the end of the string.") |  Scans for a string or a pattern in a string starting from the end of the string.  
[$sortlist](sortlist.md "Sort an associative list, an indexed list, or an indexed list of sublists.") |  Sort an associative list, an indexed list, or an indexed list of sublists.   
[$sortlistid](sortlistid.md "Sort an associative list in which the value part of each list item is an indexed list.") |  Sort an associative list in which the value part of each list item is an indexed list.   
[$webrequesttype](webrequesttype.md "Returns a value indicating the type of request from the browser.") |  Returns a value indicating the type of request from the browser.   
[$webresponsetype](webresponsetype.md "Returns a value indicating the response expected by the browser for the current DSP component instance.") |  Returns a value indicating the response expected by the browser for the current DSP component instance.   
  
Table 3. Changed Proc Statements and Functions Proc instruction |  Change  
---|---  
[sort](sort.md "Sort the occurrences in the hitlist for the specified entity.") |  Additional options for controlling entity and list sorting  
[sort/list](sortlist_1.md "Sort an associative list, an indexed list, or an indexed list of sublists.")  
[$componentinfo](componentinfo.md "Return information about a component instance.") |  A new topic parameter has been added, making it possible to retrieve a list of outer entities of the specified component instance.  
[$componenttype](componenttype.md "Return the type of the specified component instance.") |  Returns D if the component instance is a dynamic server page.  
[$webinfo](webinfo.md "Return or set information about the current web request.") |  New channels have been added and the function can be set by more Proc instructions.   
[$clock](clock.md "Return the system time or convert the argument to the Time data type.") |  Additional option for overriding the default behavior if the time zone has been defined (using $nlstimezone or $NLS_TIME_ZONE)  
[$date](date.md "Return the current date or convert the argument to the Date data type.")  
[$datim](datim.md "Return the system date and time or convert the argument to the Datetime data type.")  
[$syntax](syntax.md "Convert a string to a syntax string.") |  Additional options for pattern matching to allow searching or parsing based on locale and case (case-sensitive or case insensitive).  
[$lowercase](lowercase.md "Convert a string to lowercase.") |  Additional options for overriding the default behavior if the locale is defined ($nlslocale or $NLS_LOCALE is set)  
[$uppercase](uppercase.md "Convert a string to uppercase.")  

**Related Information**  

Uniface 9.6: Changes in Proc

Uniface 9.5: Changes in Proc

[Uniface 9.3: Changes in Proc](u93changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")

[Uniface 9.2: Changes in Proc](u9201changesInProc.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Changes in Proc](ChangesInProc9101.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")

[Uniface 9.1: Deprecated Proc](DeprecatedProc9101.md "Proc instructions that Uniface intends to discontinue are labeled Deprecated. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an obsolete concept or uses old syntax.")