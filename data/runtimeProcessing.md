[📋 Table of Contents](../toc.md)

---

# Uniface Runtime Processing

In a Uniface application, when an event occurs or a command is received, a process flow is started that can involve the startup shell used to start the application, the application components, and the entity occurrences and fields they contain. 

When developing your application, think logically about where processing should occur. For example, if you need to perform a series of data validation checks in the course of an edit session for a component, do not wait until the user tries to store the data before carrying out those checks. There are many different opportunities to script behavior in triggers and other Proc modules on all levels for you to check as you go. 

How the application responds to events and commands is determined by the how and where you script behavior in the triggers and other code containers at all levels.

## Levels of Processing

All applications feature the following levels of processing:

  * Application-level processing is associated with the startup shell. In web applications, a default startup shell for the Uniface Server is used. 

Events that trigger application-level processing can include a received message or quitting the application.

  * Component-level processing is associated with all types of Uniface component and is primarily concerned with retrieving and storing data. 

  * Entity-level processing is associated with the current entity occurrence. Runtime entities are collections of occurrences, so most entity-level processing is occurrence-level processing. It is often associated with data retrieval and store events that are initiated at the component level and cascade down to the occurrence level.

  * Field-level processing is associated with the current field in the current occurrence.

In Dynamic Server Pages, you also have server-side and client-side (in-browser) processing. 

Desktop applications can also have processing that occurs in menus of Forms and frames of Reports. 

The process flow is influenced by default Uniface behavior, user events, system events, and Proc commands. Events and commands can have cascading effects across different levels. The process flow of a typical application session takes place at all these levels, and usually in constant combination with each other.

For example, when you run a Uniface application: 

  1. Uniface creates an instance of the application shell, using the compiled definition in the application's .aps. (In the case of web applications, a default startup shell for the Uniface Server is used. ) 

  2. Uniface then activates the Application Execute trigger of the startup shell instance. The primary purpose of the Application Execute trigger is to initialize parameters and activate the first component in the application. 

  3. When activating a component, Uniface creates a component instance using the compiled component definition (for example, the .dsp or .svc file). 

  4. Uniface then processes the Execute trigger of the component. Typically the Proc in this operation contains an instruction to retrieve data into the component before displaying it or processing it.

  5. When retrieving data, Uniface processes the entity-level Read trigger for every occurrence of every entity that is retrieved from the database. The order in which processing occurs depend on the order and nesting of entities in the component structure. This determines the active path and current occurrence at runtime. 

  6. If encrypted field data is retrieved from the database, Uniface also activates the field-level Decrypt trigger for each encrypted field when reading the data, and the Encrypt trigger when writing the data back to the database. 

**Subtopics**

  * [Application-Level Processing](Application_level_processing.md)  
Application-level processing affects the whole application and refers to processing that occurs in the startup shell or Uniface (Web Application) Server from which the requested components are run.
  * [Component-Level Processing](Component_level_processing.md)  
Component-level processing affects the whole component, such as saving all the data in the component, retrieving data into the component, and printing the visible data. 
  * [Entity-Level Processing](Entity_level_processing.md)  
Entity-level processing affects the current entity and is usually occurrence-based. Much of this processing is initiated at a higher level in the component, or indirectly by a sequence of events. 
  * [Field-Level Processing](Field_level_processing.md)  
Field-level processing is associated with the current field in the current occurrence. 
  * [Header, Trailer, and Break Frame Level Processing](Header_trailer_and_break_frame_level_processing.md)  
Form and report components can contain header, trailer, and break frames that are used to show temporary variable information, such as the current date, page number, running totals and so on. By programming the Frame Gets Focus trigger of these frames, you can influence the printing behavior and the contents of these frames.
  * [Menu-Level Processing](Menu_level_processing.md)  
Desktop and Windows CE applications can have menus defined by Uniface menu objects, and the processing done via menus can affect all levels of the application. 

**Related Information**  

[DSP Component Instances](dspComponentInstances.md "DSP component instances differ from those of other components in that they are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. Uniface automatically handles communication and synchronization.")