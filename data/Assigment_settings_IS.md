[📋 Table of Contents](../toc.md)

---

# Configuration Settings: Assignment

Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings. 

In cases where no value is required, including the Uniface system setting in your assignment file causes the described behavior, that is, it defaults to ON.

If you use section headers in your assignment file, these settings should appear following the [SETTINGS] section header.

Application Appearance  
---  
[$ACTIVE_FIELD](ACTIVE_FIELD.md)|  Set the video attributes for the active field.   
[$ACTIVE_FIELD_FIRST](ACTIVE_FIELD_FIRST.md)| Enable the video attributes defined by $ACTIVE_FIELD to take precedence over those set by $fieldvideo and fieldvideo.   
$CUROCC_VIDEO|  Enable highlighting of current occurrence in all form components.   
[$CUROCC_VIDEO_HLT](CUROCC_VIDEO_HLT.md)| Specifies the combination of colors to use when $curoccvideo or curoccvideo is set to HLT in Proc.   
$DEF_CUROCC_VIDEO|  Set the default video characteristics for fields of the current occurrence.   
$DEF_VIDEO|  Set the default video attributes for fields.   
$GUI|  Select the GUI driver to use.   
$HIDE_ALL_PREVIOUS_FORMS|  Hide all previous forms when the current form is being displayed.   
$NO_BUSY|  Disable the *busy* indicator.   
$PROFILE_VIDEO|  Set the video attributes for profile characters in unifields.   
$SWAP_COLORS|  Invert the color matrix.   
Application Environment  
[$ALLOW_FOREIGN_THREADS](ALLOW_FOREIGN_THREADS.md)| Allow Uniface to handle foreign threads.   
$CENTURY_BREAK|  Determine the century in dates.   
[$CPU](CPU.md)| When running a Uniface application or server process on a multi-CPU Solaris system, specify the CPU to which it should be bound.   
$DEFAULT_TERM|  Set the default keyboard and display table name.   
$DISPLAY|  Specify a translation table for display in character-based user interface (CHUI).   
$DISPLAY_INIT|  Change the init option in the device translation table.   
$ENABLE_CACHE_ALWAYS| Allow the select cache mechanism when moving to the last occurrence.   
$ENHANCED_EDIT|  Enable GUI-dependent editing functions.   
$IOPRINT|  Specify the types of messages sent to the message frame or log file.   
$KEYBOARD| Specify a translation table for input characters.   
[$LICENSE_OPTIONS](LICENSE_OPTIONS.md)| Set options for the Distributed License Manager (DLM).   
[$MAX_CACHE_SIZE](MAX_CACHE_SIZE.md)|  Set the maximum size of occurrence that is retrieved in the select cache after subsetting.   
[$MAX_FILES](MAXFILES.md)|  Assign the maximum number of simultaneously open files.   
[$MAX_QUE](MAX_QUE.md)|  Assign the size of the input queue for asynchronous interrupts.   
[$MEMORY](MEMORY.md)| Control memory allocation for Uniface application.   
[$NET_REESTABLISH_MSGID](NET_REESTABLISH_MSGID.md)| Enable an asynchronous interrupt message when the Uniface Server reconnects.   
$NUMERIC_CHECK|  Check whether the size of the Numeric data type falls inside the limits set for the packing code.   
$NUM_NULL_CMP_ZERO|  Determine the result when Uniface compares a numeric empty string to zero.   
$NUM_SPACE_CMP_ZERO|  Determine the result when Uniface compares a numeric space to 0.   
$PUTMESS_LOG_FILE| Copy the message frame contents to one or more files.   
[$SEARCH_RESOURCES](SEARCH_COMPONENTS.md)| Specifies the location and search order of application resources.   
$SEARCH_DESCRIPTOR|  Specify the search order for descriptors for classic deployment.   
$SEARCH_OBJECT|  Specify the order of searching for compiled objects in classic deployment.   
[$SEARCH_SKELETON](SEARCH_SKELETON.md)| Specify the order of searching for layout definitions of server pages.   
[$SOAP_CALLIN_CB](SOAP_CALLIN_CB.md)| Specifies the list of services that implement callback operations for SOAP call-in.   
[$SUPPRESS_FORM_FEED](SUPPRESSFORMFEED.md)|  Remove extra form feed from the end of print output.   
$SWAP_GOLD_PROFILES| Swap the normal meaning of the profile characters with the literal characters.   
[$TEXT_FILE_EXTENSIONS](TEXT_FILE_EXTENSIONS.md)| Specify the file extensions that are treated as text files, rather than binary files.   
$TIMEOUT|  Generate an asynchronous interrupt after an inactive period.   
$TRANSCRIPT_LOG_FILE|  Copy the Transcript window contents to file.   
$VARIATION|  Assign library to be used when the application is started.   
[$VMS_FILENAME_TRANSLATION](VMS_FILENAME_TRANSLATION.md)| Determines whether square brackets in file names are treated as directory delimitors.   
NTLM_INITIAL_RESPONSE| Uniface logical that specifies how the initial message from the client is sent to an ESMTP server via the AUTH NTLM security driver.   
Character Mode  
$CHECK_BOX|  Set the video attributes for a check box in character mode.   
$CHUI_FORM_BORDER|  Assign form border properties in character mode.   
$FORM_TITLE|  Assign form title properties in character mode.   
$LIST_BOX|  Set the video attributes for a list box in character mode.   
$MENU_BAR|  Assign the position, video attributes, and behavior of menu bars.   
$MESSAGE_LINE|  Assign the position and video attributes for the message line in character mode.   
$RADIO_BUTTON|  Set the video attributes for radio group buttons in character mode.   
Character Set, Characters, and Language  
$DEF_CHARSET| Specify the default character set used for storing data in String fields with C packing code.   
[$EXTENDED_SYNTAX](EXTENDED_SYNTAX.md)| Specify which characters are allowed as extended characters (~& or ~@) in the field syntax definition.   
[$FILE_NEW_LINE](FILE_NEWLINE.md)|  Specify the character stored as the end-of-line in files written by Uniface   
[$FILENAME_CHAR_SUBST](FILENAME_CHAR_SUBST.md)| On OpenVMS, replaces characters in file names.   
[$FULL_SYNTAX](FULL_SYNTAX.md)| Specify the allowed character set for the field syntax definition, when the full character range is specified (FUL shorthand code).   
[$GAIJI](GAIJI.md)| Allow the use of Japanese Gaiji characters.   
$NEW_LINE|  Specify the character stored for end-of-line.   
$SYS_CHARSET| Specify the character set used for communication with the operating system and for communication between Uniface and non-Uniface components, if they are not Unicode-based.   
[$ZIP_CHARSET](ZIP_CHARSET.md)| Sets the character set used for reading and writing from zip archives.   
[$ZIP_NEW_LINE](ZIP_LINECRLF.md)| Sets the character to be used as the end-of-line when writing to zip files.   
Compatibility  
[$ALLOW_NOBREAK_SPACE](ALLOW_NOBREAKSPACE.md)| Allow non-breaking spaces (0xA0) in Proc code.   
[$CHECK_SIGNATURE_ID](CHECK_SIGNATURE_ID.md)| Enable checking of signature ID when activating components.   
[$DEF_BACKGROUND](DEF_BACKGROUND.md)| For components running in character mode, switch the default inverse background for Unifields off. This requires the components to be recompiled.   
[$E6_BASE_DATE](E6_BASEDATE.md)|  Store 0-1-000 for empty Time and DateTime fields.   
$HANKAKU_FONT1|  Apply single-byte storage to FONT1 for the HANKAKU character set.   
[$LEADING_LISTID_SPACES](LEADING_LISTID_SPACES.md)| Recognize or ignore leading spaces in getitem/id or putitem/id.   
[$META_IN_TRX](META_IN_TRX.md)| Set the data storage format of String fields with the U* packing code to XML or TRX.   
$MOD_VERSION|  Handle Proc modification functions as in previous versions.   
[$NO_BOM_UTF8](NO_BOM_UTF8.md)| Determines whether Uniface writes a Unicode Byte-Order-Mark (BOM) when the UTF-8 format is specified in $SYS_CHARSET or with filedump or lfiledump.   
[$NO_DB_RECONNECT](NO_DB_RECONNECT.md)| Prevents the database connector from automatically reconnecting to the database after a connection has been lost.   
$NO_LMK_NULL|  Handle empty primary key triggers as in V5.1.   
[$NO_TICKS](NO_TICKS.md)| Determines how the ticks part of date and date time fields is handled.   
$NO_VALREP_CHECK|  Disable the validation of the contents of a field against the values in the ValRep list.   
$NUMERIC_LAYOUT_CHAR|  Handle string fields or variables assigned to numeric fields or variables as in versions prior to V6.   
$OLD_ASKMESS|  Handle askmess statements as in V5.1.   
$OLD_LIB_PATH|  Use the pre-V6 search sequence for libraries of global variables.   
[$PROMPT_SCROLL](PROMPT_SCROLL.md)| Enable or disable automatic scrolling for the $prompt Proc function.   
[$SOAP_CALLIN_FAULT](SOAP_CALLIN_FAULT.md)| Determines how Uniface generates SOAP faults when an error occurs during web services call-in. It does not affect SOAP faults generated by SOAP callback operations.   
[$SPACE_FOR_MINUS_SIGN](SPACE_FOR_MINUS_SIGN.md)| Add a trailing space for suppressed trailing minus (-) signs for positive numbers.   
$STOP_ON_DIV_BY_ZERO|  Handle 4GL division by zero as in V6.   
[ $STOP_ON_VALERR](STOP_ON_VALERR.md)| Stop the Uniface validation process immediately after an error occurs.   
$STORE_BOOLEANS_AS_FALSE| When storing an uninitialized boolean, assign to it the value of FALSE, as in Uniface V7.2.   
[$UNIFIELD_NO_CR_KTT](UNIFIELD_NOCR_KTT.md)| Specify that the carriage return (CR) character in a multi-line Unifield does not go through the keyboard translation table.   
[$USE_EXTRA_JIS_CHARS](USE_EXTRA_JIS_CHARS.md)| Keep extra Japanese characters for compatibility.   
[$USP_NED_TEXTAREA](USP_NED_TEXTAREA.md)| Specifies how to render the TextArea control for a non-editable field (NED) in static server pages.   
[$V7_INCLUDE_FIELDS](V7INCLUDE_FIELDS.md)| Manage included fields (field lists) as in Uniface V7.   
$VALIDATION|  Determine the extent of validation.   
[$VMS_6_TIME](VMS6_TIME.md)| Treat time functions as in VMS 6.   
[$WIDE_CHAR_BEHAVIOR](WIDE_CHAR_BEHAVIOR.md)| Specify the character set used for String fields with the W packing code.   
Development Environment  
[$LISTING_LEVEL](LISTINGLEVEL.md)|  Produce compile listings of Proc modules.   
[$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md)| Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.   
[$SYMBOL_TABLE](SYMBOLTABLE.md)| Specifies whether symbol tables files and cross-reference data are generated during compilation.   
I/O Behavior  
[$ASYNC_OPEN_UST](ASYNC_OPEN_UST.md)|  Set the path to asynchronous.   
$CASCADE_TRIGGER|  Activate the Delete trigger for all removed occurrences.   
$DEFAULT_FLOAT|  Set the default floating point storage format (OpenVMS only).   
$FILL_DBMS_FIELDS|  Fill DBMS fields in the same way as a record-level connector.   
[$FILELOAD_SINGLE_LINE](FILELOAD_SINGLE_LINE.md)| Strip end-of-line character from empty input file when fileload or lfileload is used.   
[$MACRO_FIRST](MACRO_FIRST.md)| Cause macros to be processed before the rest of the keyboard input queue is handled.   
[$PRT_FILE_DELAY](PRT_FILE_DELAY.md)| Set the delay time for creating print files.   
$TWO_PHASE_COMMIT|  Enable two-phase commit functionality.   
None  
[$USE_AUTH_THREAD](USE_AUTH_THREAD.md)| On Unix systems only, creates a single Uniface Router authentication thread to which all authentications will be deferred.   
Network Communication  
[$DEFAULT_NET](DEFAULT_NET.md)| Set the default network path for clients, Uniface servers, or Uniface Routers.   
[$DEFAULT_TCP_HOST](DEFAULT_TCPHOST.md)| Specify the default host identifier for the local host.   
[$DNP](DNP.md)| Specify the Uniface Router default network path.   
[$NET_FMT](NET_FMT.md)| Specify the compression or conversion format of hit data returned from the server to the client.   
National Language Support  
$LANGUAGE|  Assign the language for global objects.   
[$NLS_CASE](NLS_CASE.md)| Set the default behavior for case conversion when using $uppercase and $lowercase.   
[$NLS_DATE_UNIFACE_PARSER](NLSDATE_UNIFACE_PARSER.md)| Have Uniface parse specified NLS date formats when numeric input is provided for the day of the month, month, and year. (By default, the parser supplied by the ICU libraries is used.)   
[$NLS_DATETIME_UNIFACE_PARSER](NLS_DATETIME_UNIFACE_PARSER.md)| Have Uniface parse specified NLS datetime formats when numeric input is provided for the day of the month, month, and year. (By default, the parser supplied by the ICU libraries is used.)   
[$NLS_FORMAT](NLS_FORMAT.md)| Set the default behavior for displaying data of type Number, Float, Date, Time, and Datetime.   
[$NLS_INTERNAL_TIME](NLS_INTERNAL_TIME.md)| Specify whether to use Coordinated Universal Time (UTC+00:00) as the internal time zone.   
[$NLS_LOCALE](NLS_LOCALE.md)| Set the default locale (language and country), or set locale-based processing off, for the application.   
$NLS_SORT_ORDER|  Specify the default sequencing rules used when sorting strings, or reading string data from the database with the order by clause.   
[$NLS_TIME_ZONE](NLS_TIME_ZONE.md)| Specify the external time zone to use for returning, formatting, parsing, storing, retrieving, or exchanging date and time data.   
$NO_UNIFIELDS|  Replace all unifields with edit boxes.   
$RTL_APPLICATION|  Set the orientation of the application, its forms, fields, and reports in test mode and at deployment.   
$RTL_FIELDS|  Set the position of the cursor in the field at deployment. For right-to-left applications only.   
$RTL_PRINTING|  Determine processing required when printing right-to-left fields.   
Other  
BuildozerConsumerToken | Encrypted string used by Uniface to negotiate access to Buildozer when the developer logs in to Buildozer via the Uniface Development Environment.   
Proxy Settings  
[$BYPASS](BYPASS.md)|  Set the host identifiers or IP addresses to which the UHTTP component should connect directly,and not through a proxy server.   
[$DO_NOT_USE_REGISTRY](DO_NOT_USE_REGISTRY.md)|  Specify whether the UHTTP component uses registry settings on Microsoft Windows systems.   
[$SERVER](SERVER.md)|  Set the proxy server to be used by the UHTTP component.   
[$UHTTP_DEF_PROXY_AUTH](UHTTP_DEF_PROXY_AUTH.md)| Assignment setting that determines the default authentication schema to be used by the proxy server (if used) when processing UHTTP SEND requests.   
Testing  
$DATE_TIME|  Specify a system date and time for application testing.   
[$JSON_INDENT](JSON_INDENT.md)| Format JSON output with indents to make it more readable.   
[$JSON_SHOWNAMES](JSON_SHOWNAMES.md)| Show fully qualified names in JSON streams as extra attributes of fields and entities.   
[$PROC_LOG_FILE](PROC_LOGFILE.md)|  Specify the profiling log file.   
[$PROC_PROFILING](PROC_PROFILING.md)|  Enable Proc profiling in your application.   
[$PROC_PROFILING_SEPARATOR](PROC_PROFILING_SEPARATOR.md)|  Set the profiling format.   
[$PROC_TRACING](PROC_TRACING.md)| Activate Proc tracing in your application   
[$PROC_TRACING_ADDITION](PROC_TRACING_ADDITION.md)| Add a prefix, which can contain a string or expression, to each line of Proc tracing information.   
$TEST_MODE_COMPONENTS|  Allow the most recently compiled component to be instantiated in a running application.   
Uniface Router  
[$MAX_CLIENTS](MAXCLIENTS.md)|  Specify the maximum number of clients that the Uniface Router can accept for a shared Uniface Server.   
[$MAX_MONS](MAXMONS.md)|  Specify the maximum number of Uniface Router Monitors that the Uniface Router can accept.   
[$MAX_SERVERS](MAXSERVERS.md)|  Specify the maximum number of shared Uniface Servers that the Uniface Router can start. This setting is not applicable to exclusive servers.   
[$NET_TIMEOUT](NET_TIMEOUT.md)| Specify the maximum length of time that one or more specified network activities can continue. Activities that can be timed out include establishing a connection to the Uniface Router. or an idle process.   
[ $PRIV_MON_USER](PRIV_MON_USER.md)|  Specify the privileged user account under which the Uniface Router runs and which can be used to start and stop Uniface Routers and Servers using the Uniface Router Monitor or the UROUTMON component.   
[$USE_PMQ](USEPMQ.md)| Specify that the Uniface Router is to create a postmessage queue for each postmessage target application and an apart thread to deliver the postmessages from the queue to the target application.   
Web Application Environment  
[$CODE_BASE](CODE_BASE.md)|  Specify the location of the web syntax applet files.   
$HTML_GENERATION|  Set the number of comment lines Uniface inserts in a web page generated from a server page.   
[$JS_BASE_URL](JS_BASE_URL.md)| Specify the URL where JavaScript files for dynamic server pages are located at runtime.   
[$SERVER_SECRET](SERVER_SECRET.md)| Specifies a unique string to be used as a key in calculating the hash-values used to protect non-editable fields from being modified in a web browser.   
[$UNIFACE_RUNTIME_BASE_URL](UNIFACE_RUNTIME_BASE_URL.md)| Specify the URL where the runtime JavaScript and CSS files for Uniface are located.   
[$WEB_CODE_BASE](WEB_CODEBASE.md)|  Specify the location of the web syntax applet files.   
[$WEBGEN_X_FOR_DEFAULT](WEBGEN_X_FOR_DEFAULT.md)| Determines the default value of the x-for placeholder attribute for attached labels in static server pages.   
[$WEBGEN_X_ID_DEFAULT](WEBGEN_X_ID_DEFAULT.md)| Determines the default value of the x-id placeholder attribute for fields in static server pages.   
[$WEBGEN_X_ID_INSNAME](WEBGEN_X_ID_INSNAME.md)|  Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute.   
[$WEBKEY](WEBKEY.md)| Specifies a unique string to be used as a key in calculating the hash-values used to protect non-editable fields from being modified in a web browser.   
JVM_OPTIONS| Uniface logical for setting options for the Java Virtual Machine used in XSLT transformations.   
 UHTTP_DEF_AUTH| Uniface logical that determines the default authentication schema to be used by the web server when processing UHTTP SEND requests.   
UHTTP_WPOST_FORM| Uniface logical that, on Windows platforms only, determines whether a default Content-Type header is added to POST requests.   
UWEBOUTPUTFILTERS| Uniface logical that specifies a comma-separated list of plug-in components that can add JavaScript to web pages generated by DSPs and USPs.   
  
**Related Information**  

Assignment Files