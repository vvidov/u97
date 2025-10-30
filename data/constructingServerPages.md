[📋 Table of Contents](../toc.md)

---

# Constructing Server Pages

Constructing server pages is an iterative process in which you define the data that the component will access, the layout and appearance of the web page, and its behavior in response to user actions.

## Before You Begin

  * If the component will access data stored in a database, ensure the application model is defined. For more information, see Modeling the Application.

  * If you plan to base the component on a component template, ensure that the template is defined first. For more information, see Defining Component Templates.

  1. From the Start Page, select Web or Mobile, and click the link for the type of server page you want to create. 

Alternatively, from the Editors menu, choose Dynamic Server Page or Static Server Page.

Either the Open dialog is displayed, or the last edited server page is displayed.

  2. Depending on the context, do one of the following:

     * In the Open dialog box, click the New Object icon, enter a Name and optional Description, and click OK. 

     * In the editor, choose File ► New, and enter the server page name in the displayed dialog box.

  3. If you want to base the component on a component template, click Yes when prompted, or select the checkbox in the New Component dialog box. 

  4. If you do not see the Server Page Layout Editor, choose View Layout Editor from the main menu.

  5. In the Component Editor, define the component entities and data structure. For more information, see Define the Component Structure of Server Pages.

  6. Copy the component structure to the layout. For more information, see Insert Uniface Objects in the Server Page Layout.

  7. Enhance the layout of a server page as desired. For more information, see Using the Server Page Layout Editor.

  8. Program the behavior of the component.

For dynamic server pages, you can use both Proc and JavaScript (for client-side code execution). For static servers pages, you can only use Proc.

  9. For static server pages, use the <x-subst> tag to substitute some Proc functions or include files. For more information, see Substituting Proc Functions and Including Files in Static Server Pages.

  10. Compile and test the server page. 

Choose File ► Compile, then File ► Test.

A dialog box with the specified URL followed by the server page name appears:  

  11. Compile and test the server page. 

     1. In the Component Editor toolbar, click the Compile icon, then the Test icon. ( ![COmpile component icont](../images/compile.gif),  ![Test component icon](../images/test.gif) )

A dialog box with the specified URL followed by the server page name appears:  

     2. Click OK to start the server page in the test browser.

You can set the test browser and other preferences by choosing Utilities ► Preferences ► Test Mode. For more information, see Configuring the Web Test Environment.

**Subtopics**

  * Define the Component Structure of Server Pages  
The component structure specifies the data entities required by the component and how they are related to each other. Modeled component entities can be renamed to reference entities in the application model, inheriting their properties and behavior. Non-modeled component entities can be used for transitory, non-database data. 
  * Insert Uniface Objects in the Server Page Layout  
When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.