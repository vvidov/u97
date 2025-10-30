[📋 Table of Contents](../toc.md)

---

# Creating the User Interface

The user interface of a Web application consists of server pages rather than forms. You can choose to use dynamic or static server pages, but in most cases dynamic server pages offer more flexiblity.

  1. Decide whether to use dynamic or static server pages, or a combination. 

For more information, see [Differences Between Static and Dynamic Server Pages](differencesBetweenIAandRIAApplications.md).

  2. Optionally, convert existing forms to the desired type of server page.

Converting forms can be helpful if they contain a lot of Proc code, but be aware of the following: 

     * Only the component structure and Proc code in the triggers that are available in a server page is preserved. 

     * The original layout in the form is lost. 

     * Proc code in the triggers that are not available in server pages, such as Form Gets Focus trigger, is lost.

     * The Get State, Set State and Defines triggers are empty. If you define a new server page, these triggers contain default code needed for Unifaces state management. 

To convert forms: 

     1. Open the form and choose File ► Convert ► To Type Server Page. 

     2. Create a new server page as a temporary location for default code you want to use in converted server pages. 

     3. Copy the pre-defined code from the triggers in the temporary server page to your converted server page.

     4. Create a layout for the server page. 

  3. Create new server page components for forms that can't be converted or that require a complete new design or layout. For more information, see [Constructing Server Pages](constructingServerPages.md "Constructing server pages is an iterative process in which you define the data that the component will access, the layout and appearance of the web page, and its behavior in response to user actions.").

  4. Implement a new design for features that have no equivalent in server pages. For more information, see [Differences Between Client/Server and Web Applications](differencesBetweenCSAndWebApplications.md "When developing Uniface web applications, you need to be aware that they differ from Uniface client/server applications. They are constructed using different user interface elements, they are deployed in a different environment, and they need to be programmed differently.").

  5. Re-implement Proc in the the Execute trigger as an operation.

The sequence of the triggers activated in the Web environment is different from other client/server environments. Some Proc code doesnt work in the Web environment.

In the client/server application, the Execute trigger of a form is activated only the first time the form starts to run. Subsequent user interactions directly invoke the trigger related to the interaction. In the Web application, each time an HTML request is sent, it starts a whole sequence of triggers, for example, Get State, Execute, <Detail> of the submit button, Set State. For more information, see Execution Sequence of Triggers and Operations in Web Applications.

For static server pages, it is best to define an operation containing a webget and webgen Proc statement in the server page and set the Action URL of the server pages <form> property to this operation. In this way, the Proc code in the Execute trigger is only executed once and the subsequent HTML requests are lead to the operation. For more information, see [Calling Operations on Static Server Pages](Calling_Operations_From_URL.md "You can call operations on a static server page by extending the URL to include the operation name, or by specifying the operation in the Action URL attribute of the <form> element of a static server page. This provides a mechanism for sharing state information between USPs.").

  6. Replace edit with webgen.

In the trigger of the form, the Proc statement edit is often used. In the server page, it should be replaced by webgen.

  7. Re-implement other unsupported Proc code.

Proc statements such as askmess and $next do not work in a Web environment and others such as putmess behave differently in a Web environment. For more information, see [Proc for Dynamic Server Pages](procInDsps.md "Some Proc instructions are specific to web applications \(including static server pages\). There are also some that are unique to dynamic server pages. They are used to read data into the component, and generate responses to be sent to the client, and to activate Proc modules on the client or the server.") and [Proc for Static Server Pages](Proc_Instructions_in_Web_Application.md "Several Proc instructions are specific to web applications, and some other Proc instructions behave differently in web applications or are inapplicable.").

You need to implement such functions using other tools such as JavaScript or use Uniface functionality. For example, use the confirm function in JavaScript to implement an askmess, or generate a page in Uniface with the message and buttons representing the replies. 

  8. Activate other server pages and services

If an operation or the Execute trigger with parameters is called from a browser, it cannot use the params statement to declare parameters. Instead, use $webinfo("input") to get parameters.

In the server page layout, the item used to call this operation or the Execute trigger also needs to be updated. For example, SP2 is activated from SP1 by clicking a button. The <Detail> trigger of the button is:
         
         activate "SP2".op(P1,P2)

You can replace the button with a hyperlink that has a link value leading to SP2.op, and attach the parameters in the end of the URL. For more information, see [Calling Operations on Static Server Pages](Calling_Operations_From_URL.md "You can call operations on a static server page by extending the URL to include the operation name, or by specifying the operation in the Action URL attribute of the <form> element of a static server page. This provides a mechanism for sharing state information between USPs.").

  9. Implement a data paging mechanism to replace the stepped hitlist functionality available in forms.

  10. Implement state management.

If the server page needs to be stateful, for example, the values of its component variables need to be kept between each HTML request, you need to implement your own state management or use Unifaces state management. For more information, see [State Management Mechanisms](State_Management.md "The stateless nature of the HTTP protocol means that Uniface server pages are stateless and must explicitly implement state management using one or more of the available state management mechanisms.").