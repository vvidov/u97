[📋 Table of Contents](../toc.md)

---

# APIs: Uniface Components

Uniface component APIs are internal Uniface components that enable users to interact with many third-party applications and standards and to access public Uniface internal data and functionality. They are activated, as any normal component, by means of calls to their operations. 

Most component APIs are automatically available. However, USYSSTAT must be explicitly imported and compiled.

**Subtopics**

  * UHTTP  
The Uniface UHTTP component is an HTTP client that is used for sending and receiving HTTP requests and responses. It provides operations for executing HTTP requests used for web applications and RESTful web services. 
  * UPOPMAIL  
UPOPMAIL is an internal component that provides operations for sending and receiving email using SMTP and POP3 servers.
  * UROUTMON  
UROUTMON is an internal component that enables you to write your own 4GL Uniface Router monitor to access and modify the Uniface Router's parameters and settings. 
  * USYSNET  
USYSNET is an internal component that handles authorization requests for network paths included in the [XLOGIN] section of an assignment file. 
  * USYSSTAT  
USYSSTAT is a Uniface component that provides operations from managing component state. 
  * USYSXSLT  
USYSXSLT is a Uniface component that provides services for transforming XML streams at runtime using XSLT stylesheets. 
  * UTIMER  
UTIMER is an internal Uniface component that sets a timer that can post messages to a specified component instance as a notification that a specified time period has elapsed. It can be used, for example, to check status or to poll a database at regular intervals. 
  * UXMLWRITER  
UXMLWRITER is an internal Uniface component that enables you to generate XML documents rather than having to code each character in the XML stream yourself.
  * UXMLREADER  
UXMLREADER is an internal Uniface component that enables you to parse XML documents stored in files, fields, or variables.
  * SAX Callback Operations  
SAX callback operations are APIs that can be implemented on a user-defined SAX event handler. They enable you to use the parser information to manipulate and analyze XML data, and handle any errors that may be encountered.