[📋 Table of Contents](../toc.md)

---

# Update Web Applications for Web Security Enhancements

The WRD 5.1 introduces web security enhancements that may require updates to your existing web applications, especially if you use cookies.

  1. When writing cookies, ensure that secure attribute is appropriately set for content of the cookie and the HTTP protocol. 

By default, it is set to true if communication is via HTTPS, and to false if communication is via HTTP. If you rely on the default behavior, the cookie can no longer be shared between HTTP and HTTPS requests. 

If your current application switches between HTTP and HTTPS and shares one or more cookies, you need to ensure the secure attribute is explicitly set to false. 

![Caution icon](../images/caution_icon.jpg)Caution:

You should only do this only if you are sure that these cookies do not contain sensitive data. Otherwise, we suggest that you change your application to avoid this potential security problem. Cookies containing sensitive data should only be communicated via HTTPS sessions and should have their secure attribute set to true. For more information, see [$webinfo: Cookie Channels](webinfo_cookies.md "Use these channels to set the properties of a cookie and write state information to a cookie.") and [Cookies Containing Sensitive Data](sensitiveCookies.md "Cookies are vulnerable to man-in-the middle attacks if their secure attribute does not match the session connection \(HTTP or HTTPS\).").

For example:
         
         variables
          string vCookieValue, vCookie 
         endvariables
         
         ; define the cookie 
         putitem/id vCookieValue, "name", "John"
         putitem vCookie, -1, vCookieValue
         
         ; define the cookie attributes
         putitem/id vCookie, "version", "1"
         putitem/id vCookie, "secure", "F"    ;enable the cookie to be shared between HTTP and HTTPS
          
         ; assign the list to the COOKIESOUT channel
         putitem/id $webinfo("COOKIESOUT"), "COOKIE1", vCookie

  2. For session cookies, ensure that the httponly cookie attribute is appropriately set. 

By default, it is set to true, which ensures that the cookie can only be sent back to the web server on further HTTP(S) requests. It cannot be accessed from other sources, such as JavaScript. 

![Note icon](../images/note_icon.gif)Note: 

This behavior is browser-specific, but new browsers should handle this correctly.

This property is only applied if the WRD runs in a web server or servlet engine that supports the Java Servlet API 3.0, such as Tomcat 7.0.

If you share a cookie between the Uniface web application and JavaScript on the browser, you need to explicitly set this attribute to false. For example:
         
         variables
          string vCookieValue, vSessionCookie 
         endvariables
         
         ; define the cookie using a generated session ID
         putitem/id vCookieValue, "sid", $UUID
         
         ; define the cookie attributes
         putitem vSessionCookie, -1, vCookieValue
         putitem/id vSessionCookie, "version", "1"  ; type 1 cookie
         putitem/id vSessionCookie, "httponly", "F" ; share between web server and JavaScript
         
         ; Assign the list to the COOKIESOUT channel
         putitem/id $webinfo("COOKIESOUT"), "MYSESSION", vSessionCookie

For more information, see [$webinfo: Cookie Channels](webinfo_cookies.md "Use these channels to set the properties of a cookie and write state information to a cookie.") and Session Management for Web Applications.

  3. If you are using JRE 1.4 or lower, you need to upgrade to JRE 1.5 or higher. 

The WRD 5.1 supports JRE 1.5 or higher. The JRE provided by Uniface is 1.6.

  4. Optionally, edit the web.xml file of your web application to: 

     * Remove the TESTABLE servlet setting for the WRD, or explicitly set it to false. 

The default value of this setting has been changed to false. 

The TESTABLE setting should only be used during development and testing to confirm version of the WRD and servlet engine, and to confirm that the WRD is running. It should not be used for a deployed application in production environment. For more information, see [TESTABLE](TESTABLE.md "Specifies whether the test page \(Uniface Test Middleware Response \) can be displayed.").

     * Remove the TESTWRD servlet definition from the web.xml file. The TESTABLE setting provides functionality required to confirm that the WRD is running, and this definition has no other use.

**Related Information**  

[Uniface 9.5: Documentation Updates for Patches](u95docUpdatesForPatches.md "The Uniface Library for 9.6.01 includes documentation updates resulting from fixes of software and documentation issues, including those fixed in patches on Uniface 9.5 through to patch E111.")