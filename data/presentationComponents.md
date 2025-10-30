[📋 Table of Contents](../toc.md)

---

# Presentation Components

Presentation components are used to present and gather information. They provide the user interface that enable users to interact with the data.

The Uniface presentation components for desktop applications are the form and the report. For web applications, they are the dynamic server page and the static server page. 

Forms and reports can access the database directly and incorporate business logic. However, to create scalable applications you should limit the functionality of presentation components to gathering and presenting data, and delegate business logic and data access to services.

Presentation components have the following characteristics:

  * Layoutinformation is arranged on a component for visual display. Layout properties, such as colors, fonts, position, and dimensions determine the appearance of the component and its data.

  * Widgetsfields and entities are associated with widgets, such as an edit box, check box, and so on, that determine how the data is presented.

  * Decorationscomponent contents can be visually grouped using decorations such as frames, lines, and splits. Text appearing on components can be labels associated with specific fields or component text.

The type of component imposes restrictions on what you can do in terms of both the presentation and the functionality. Thus dynamic server pages enable more responsive web pages than static server pages.  For example, server pages can only use HTML-based or JavaScript-based widgets and need to be coded for a stateless environment. Reports cannot have widgets intended for input from the user and usually require code to handle printing. 

Forms and reports can access the database directly and incorporate business logic. However, to create scalable applications you should limit the functionality of presentation components to gathering and presenting data, and delegate business logic and data access to services. 

In server pages, the split between the presentation and logic layers is much more strictly defined. 

**Related Information**  

Presentation Tier

[Developing Desktop Applications](desktopAppsIntro.md "You can use Uniface to build desktop applications that run under Windows, or even as character-based applications.")

Developing Web Applications

[Developing a Mobile App](developingMobileApps.md "Uniface's mobile solution is based on web technologies, so mobile development starts with creating a responsible web application that is tailored to possibilities and limitations of mobile devices.")

[Defining Forms for Windows CE Applications](definingFormsforMobile.md "When creating forms for mobile applications, it is recommended that you define templates that set the dimensions and properties as recommended in the these guidelines.")