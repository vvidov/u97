[📋 Table of Contents](../toc.md)

---

# Uniface Reference

The Uniface Reference collection assembles all reference documentation in one place for easy access, including Proc language instructions, API calls, trigger and widget descriptions, messages, settings, and so on .

For information on the syntax used in reference documentation, see [Documentation Conventions](DocumentationConventions.md "The Uniface documentation employs a number of conventions for documenting the syntax and user interface of Uniface products.").

**APIs**  

APIs: 3GL Functions

[APIs: Database Connector Interface](APIs_DatabaseConnectorInterface.md "The Database Connector Interface is an API for building customized database connectors.")

[APIs: JavaScript](javaScriptApi.md "The Uniface JavaScript APIs are object-oriented programming interfaces that make it possible to execute code of dynamic server ages in the browser, without round-trip processing to the server.")

[APIs: Java Call-In Classes and Methods](Java_call_in_methods_IS.md "Java applications call in to the operations of a Uniface component via the URB. Uniface generates Java classes and methods based on the the components signature.")

[APIs: Security Driver](SecurityDriverAPIIntro.md "Uniface provides an API for creating custom client/server and SMTP security drivers. The API include files for the C compiler and libraries are provided in the Uniface\\3gl directory.")

[APIs: Session Management](apsSessionManagement.md "The session management API provides an interface to the Web Request Dispatcher \(WRD\) that enables you to change and control the HTTP session. You can invalidate the current session, or create a new session with \(or without\) the same state information and session attributes.")

[APIs: Uniface Components](Operations_of_internal_components.md "Uniface component APIs are internal Uniface components that enable users to interact with many third-party applications and standards and to access public Uniface internal data and functionality. They are activated, as any normal component, by means of calls to their operations.")

**Configuration Settings**  

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")

[Configuration Settings: Initialization](INI_settings_IS.md "Initialization settings are used to configure the application on a specific platform.")

Configuration Settings: Uniface Servlet

**Messages**  

[I/O Message Levels](I_O_message_level.md "Most of the messages that appear in the message frame are those that are determined by the I/O message level. The I/O message level is a number that is determined by adding up the codes of the desired messages.")

[Database Connector Requests](DBMS_driver_requests.md "Database connector requests are recognized by every Uniface DBMS connector. Each request is identified by an alphabetic character, such as O for Open or S for Select. You need to know these requests and the modes that some of them use, when analyzing I/O messages in the message frame.")

Uniface Messages

**Proc**  

[Proc: Data Types](DataTypes.md "Data types define the characteristics of the data and determine how Uniface handles the data during processing and storage. They are specified for parameters, variables, and return values in Proc, as well as for fields, global variables, and component variables.")

[Proc: Statements](Proc_statements_IS.md "The Uniface Proc language consists of a series of Proc statements that cause Uniface to perform specified actions, such as running a form, retrieving data, locking an occurrence, calling another Proc module, and so on.")

[Proc: Functions](Proc_functions_IS.md)

[Proc: Precompiler Directives and Compile-Time Constants](Precompiler_processing_IS.md "Precompiler directives and compile-time constants enable you to produce generalized, reusable Proc code. They allow you to determine the exact composition of the Proc code that will be compiled.")

[Proc: Predefined Operations](PredefinedOperations.md "Predefined operations consist of selected component triggers, which are treated as the component's default operations, and reserved operation names that can be explicitly implemented in the Operations trigger of a component.")

[Proc: Struct Functions](structHelperFunctions.md "Struct functions enable you to get information about a Struct \(such as the number of members it has\), get or set Struct annotations, or perform actions such as inserting and moving Strut members. Syntactically, they are treated as Struct members and are accessed using the de-reference operator \(->\). However, they are not part of the Struct member list and they do not have an index.")

**Properties and Definitions**  

[Development Object Properties](devObjectProperties.md "You can view the description of a specific property the selecting it in the Define Properties form and pressing F1.")

[Field Definitions](fieldDefinitions.md "When defining fields, you can specify the field interface, syntax, and layout definitions, either directly or in a template.")

**Triggers**  

[Triggers: Standard](Triggers_IS.md "Standard triggers are containers for Proc code that is executed when the event associated with the trigger occurs.")

[Triggers: Extended](Extended_triggers_IS.md "Extended triggers are script modules that are executed in response to events associated with a widget. They can be fired as a result of user actions, such as clicking a widget, or they can be invoked by the callfieldtrigger Proc command.")

**Uniface**  

[Command Line Switches](Command_line_switches.md "When you start a Uniface application or server, you can optionally supply parameters and qualify the session using command line switches. The switches can be used to compile objects, start a utility, provide information on the location of files, apply operating constraints, and so on. They remain in effect for the duration of that application session.")

[Uniface Files and Executables](Executables_IS.md "During installation, a large number of files and executables are installed. Some of the most important are described here.")

Uniface XHTML Elements for Static Server Pages

[Names of Uniface Objects](Names_of_objects.md "When naming Uniface objects, use the allowed syntax for the object name and avoid using words that are reserved for use within Uniface and your own environment, including your operating systems and DBMSs.")

[Reserved Words](Reserved_words.md "Reserved words are terms that cannot be used to name your Uniface objects.")

[Maximums](Maximums.md "The maximum values that occur throughout Uniface are inherent limits that you need to consider as you develop applications. Your DBMS or operating system may impose further restrictions of its own.")

[Retrieve Profile Characters](PROFILE_CHARACTERS.md "A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.")

[Uniface Glyphs](Glyphs.md "Uniface delivers an extensive set of glyphs for use in its own tools and editors. New glyphs are added in each new version of Uniface, sometimes replacing older glyphs, sometimes as additions.")

**Widgets**  

Widgets: Forms and Reports

[Widgets: Dynamic Server Pages](dspWidgets_intro.md "Dynamic server page widgets determine the appearance and layout of fields and labels. Uniface provides a pre-defined set of logical widgets.")

[Widgets: Static Server Pages](HTML_controls_IS.md "Widgets for static server pages \(USPs\) are HTML controls that determine how data is represented in the web page. Compared to the widgets available for forms and dynamic server pages, HTML controls are fewer in number and have a more limited set of properties.")

**XML**  

XML Constructs