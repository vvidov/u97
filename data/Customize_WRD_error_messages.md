[📋 Table of Contents](../toc.md)

---

# Customize WRD Error Messages

Uniface provides a set of WRD error messages, which you can customize to your liking. 

To modify the WRD error messages: 

  1. Locate the appropriate HTML file:

WebAppDirectory\error_Language\errGSS.htm

     * WebAppDirectoryphysical directory corresponding to the Web applications virtual directory, for example UnifaceInstallDir\uniface\webapps\uniface\WEB-INF

     * Languagetwo-letter code specifying the national language of your errors, for example, en for English, and nl for Dutch.

     * Gone-digit number indicating the group number of the error. Allowed values are 0 = General, 1 = Server Extension, 2 = Core, and 3 = Middleware.

     * SSsequential two-digit number, starting at 00. This, along with the group number, indicates the actual error.

In the default Tomcat configuration, you can find English error files under the directory:

UnifaceInstallDir\uniface\webapps\uniface\WEB-INF\error_en

  2. Modify the error text as required, in keeping with the rest of your web site.