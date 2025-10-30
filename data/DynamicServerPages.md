[📋 Table of Contents](../toc.md)

---

# Dynamic Server Pages

Dynamic Server Pages(DSP) components define the user interface of web pages that can be incrementally and dynamically updated. They can be used in rich interactive web applications and in cross-platform mobile apps.

Compiling a dynamic server page creates a deployable server-side file with the extension .dsp. When executed, this component generates the HTML required to present the data and the layout in the client browser. 

Dynamic server pages differ from desktop components in that, at runtime, they are splita non-persistent part runs on the server, and a persistent part runs in the client browser or mobile app. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. A JavaScript-based runtime engine in the client provides the mapping between the client and server sides of the component. For more information, see [Component Instances](component_instance.md "A component instance is a runtime version of a Uniface or non-Uniface component. It is possible to have multiple instances of the same component running simultaneously.").

Dynamic server page components provide the following features:

  * Incremental and full-page updating at runtime. 

Unlike static server pages, which regenerate a complete page every time a request is sent from the browser to the server, dynamic server pages can update parts of the web page. This reduces the amount of data that needs to be transferred and helps to improve performance. For more information, see Client-Server Communication in DSPs.

  * Support for manipulating data from both the server and the browser. 

Uniface provides a JavaScript API for addressing data in the server page as JavaScript objects. This makes it possible to manipulate data in the browser (for example, changing the appearance of a field or exchanging data between embedded component instances) without having to go back to the server. For more information, see Executing Logic in the Browser and APIs: JavaScript.

  * Rich set of HTML-based widgets. 

Dynamic server pages have their own set of logical widgets for displaying data. Many of these widgets are mapped to HTML5 controls which can be rendered slightly differently, depending on the browser and the device. This makes it possible for a single widget, such as a date picker, to be displayed using the native appearance typical of Windows, Android or iOS operating systems. For more information, see [Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.").

  * Nested components. The DspContainer widget makes it possible to embed and nest multiple components into a single server page. This helps to isolate data that needs to be updated, and allows different DSP instances to be assigned to a container dynamically. For more information, see [DspContainer](dsp_dspContainer.md "The DspContainer DSP widget provides a mechanism for embedding multiple DSPs in a Web page.").

  * Well-formed HTML layouts with ID-based binding to data and logic. 

Fields in the component structure are represented by HTML elements in the layout. Each element has an id attribute that identifies the field that it is bound to. 

  * Client-side syntax-checking. For more information, see Syntax Checking in Dynamic Server Pages.

## Runtime Considerations

When the Uniface Server first receives a request for a dynamic server page, it generates an HTML document based on the component definitions and sends it to the browser. The first time the complete page is generated, this includes references to the JavaScript files required for the Uniface runtime engine, and CSS files required for formatting the page, as well as the layout. The JavaScript commands initiate the communication process between the client and server side of the DSP. The data that is then passed between the client and server consists of JSON streams containing the entity, occurrence, and field definitions, and their data.

The header of the HTML document that is sent to the client as part of a full page load contains a set of links and script tags that reference CSS and JavaScript files, which are typically located in the webapps/uniface directory. The set of JavaScript and CSS files that is referenced is determined by the logical widgets used in the component, and the physical widgets to which they are mapped. 

![Note icon](../images/note_icon.gif)Note: For dynamic server pages to work, JavaScript must be enabled in the browser. In some browser-operating system configurations (such as Internet Explorer 8 running on Windows Server 2008), this may still result in security warnings. In this case, you need to add the providers of these JavaScript files (Uniface and Cordova) as trusted providers.

The order in which CSS and JavaScript files are loaded is determined by their location in the layout. You may want to add your own set of files, which have dependencies on the Uniface files. In this case you need to control the load order. To do so, you need to define a placeholder for Uniface JS and CSS in the layout. This ensures that the Uniface Javascript and CSS is loaded precisely when required. For more information, see [Controlling the Load Order of JavaScript and CSS](ControlLoadOrderofJSandCSS.md "It is possible to insert your own JavaScript and CSS into the HTML that Uniface generates for dynamic server pages.").

Logical to physical widget mappings are configurable. By default, Uniface maps to HTML 5 elements, but you switch this to use JavaScript-based web widgets. You can configure these mappings using the usys.ini file. For more information, see [Change Widget Mappings for Dynamic Server Pages](changeDspWidgetImplementations.md "Prior to Uniface 9.7.01, many widgets for dynamic server pages were mapped to Dojo JavaScript widgets. By default, these DSP logical widgets are now mapped to HTML5 controls. However, Uniface continues to deliver the JavaScript widgets, and you may wish to continue using them.").

**Subtopics**

  * [DSP Component Instances](dspComponentInstances.md)  
DSP component instances differ from those of other components in that they are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. Uniface automatically handles communication and synchronization.
  * [Widgets for Dynamic Server Pages](dspWidgets.md)  
The Dynamic Server Page (DSP) features a rich set of widgets for presenting data in the browser. 
  * [Entity and Occurrence Properties in Dynamic Server Pages](dsp_DefEntity.md)  
In Dynamic Server Page components, you can manipulate the widget properties of entities and occurrences in the runtime component using Proc or JavaScript. It is not possible to set these properties declaratively.
  * [Triggers in Dynamic Server Pages](dspTriggers.md)  
Triggers in dynamic server pages can be fired by the system or in response to user actions. DSP widgets have interactive triggers that may be executed on the server or on the client, depending on how they are implemented.
  * Proc for Dynamic Server Pages  
Some Proc instructions are specific to web applications (including static server pages). There are also some that are unique to dynamic server pages. They are used to read data into the component, and generate responses to be sent to the client, and to activate Proc modules on the client or the server. 
  * Data Type Mapping Between Uniface and JavaScript  
Uniface provides implicit data type mapping between Uniface and JavaScript for data fields. 
  * Syntax Checking in Dynamic Server Pages  
Uniface always performs server-side syntax checks when data in a dynamic server page (DSP) is submitted. It is also possible to perform browser-side syntax checks, so that errors are flagged before incorrect data is submitted to the server. 
  * Client-Server Communication in DSPs  
At runtime, dynamic server pages are split into a non-persistent server layer that generates HTML, CSS, and JavaScript, and a client layer that handles user input and synchronisation with the server layer. Communication between the client and server layers is asynchronous, via HTTP requests and responses over the internet.
  * Executing Logic in the Browser  
Uniface provides extensive support for executing logic in the browser, making it possible to reduce unnecessary data exchange between the client and the server.
  * [Implementing External Client-Side Triggers and Operations](ClientSideTriggersAndOperations_ImplementingExternal.md)  
You can create your own JavaScript definitions using your preferred editor. However, the operations or triggers must be made available in the runtime component.
  * Client-Side Data Storage  
Uniface dynamic server pages support client-side storage of data in a browser-based database, which makes it possible to save data locally when there is no connection to the server. This can be useful when you want to display read-only information that has previously been downloaded, or to save modified data until it can be synchronized or uploaded to the server.
  * [Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md)  
Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.

**Related Information**  

[Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md "Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.")

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")

State Management Mechanisms

[Programming in Static Server Pages](Coding_in_Web_Application.md)