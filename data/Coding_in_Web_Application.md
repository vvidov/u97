[📋 Table of Contents](../toc.md)

---

# Programming in Static Server Pages

When programming web applications created with static server pages, you need to consider the following: 

  * Some triggers are not available in Web environment. For more information, see Triggers in Static Server Pages.

  * Interactive Proc is limited and you should consider the use of fields, functions, and HTML pages to pass messages and warnings to your users. Some Proc instructions are specific for Web applications, such as $webinfo, which allows you to access objects in a HTTP request including all Web server variables. For more information, see Proc for Static Server Pages.

  * The scope of variables is slightly different from a Uniface client/server implementation because server pages have a limited lifetime and do not exist between the initial display and the submission of a page. For example, the value of a component variable is deleted after a HTTP request is handled. You need to use a state management to keep the value. 

Some triggers can be used to maintain state information. For more information, see State Triggers. 

Uniface also provides several state management mechanisms. For more information, see State Management Mechanisms.

  * Operations called from a URL cannot have parameters defined in their signatures. For more information, see [Calling Operations on Static Server Pages](Calling_Operations_From_URL.md "You can call operations on a static server page by extending the URL to include the operation name, or by specifying the operation in the Action URL attribute of the <form> element of a static server page. This provides a mechanism for sharing state information between USPs.").

You can use Proc code to build hyperlinks and other HTML code dynamically. In a complex application, you can move the user interface coding to the HTML page itself, for example, using JavaScript to define page behavior. For more information, see JavaScript.