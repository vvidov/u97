[📋 Table of Contents](../toc.md)

---

# Uniface Cookies

Uniface provides a cookie mechanism for state management. It also provides predefined Proc code in the Get State and Set State triggers so that the state of component variables are maintained automatically

On the browser side, a cookie or the ID of a cookie is kept in memory. By default, a cookie expires when the browser is closed, but if an expiration time is specified, it is written to disk. To use cookies, the browser client machine must allow cookies.

Uniface supports single unnamed cookies and multiple named cookies. You can use $webinfo to set the properties of a cookie and write state information to a cookie.

Some Web servers have limitations on the size of a cookie and some browsers do not accept cookies. In this case, consider using URL-based state management.

## Single Cookies

If you only need a single cookie, you can use $webinfo("USERCONTEXT") to read and write the cookie. 

## Multiple Cookies

To use multiple cookies, use $webinfo("COOKIESIN") and $webinfo("COOKIESOUT") to read and write cookies. For example, you can create a cookie to store some preferences for the application that remain stored on the client side for an unlimited time. In another cookie, you can store some retrieve profiles that the user uses in this session (expires at session end).

In the Get State and Set State trigger, Uniface generates some predefined Proc code for setting and retrieving the values of component variables. You can modify the code to add the desired data in the cookie, or to build up multiple cookies.

**Subtopics**

  * Using Uniface Default Cookies for State Management  
Uniface's default cookie mechanism makes use of the default Proc code supplied in the Get State and Set State triggers.

**Related Information**  

Using Uniface Default Cookies for State Management

[Uniface URL-Based State Management](UnifaceURL_based_Mechanism.md "A session is a lasting connection between a Web user and Uniface Web Application Server. It starts when a user starts to access a Web application and ends when the browser is closed, the time is expired, or the user logs out. Uniface generates a session ID for each session.")

[Cookies Containing Sensitive Data](sensitiveCookies.md "Cookies are vulnerable to man-in-the middle attacks if their secure attribute does not match the session connection \(HTTP or HTTPS\).")