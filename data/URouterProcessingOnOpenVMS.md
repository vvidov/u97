[📋 Table of Contents](../toc.md)

---

# Uniface Router Processing on OpenVMS

When the Uniface Router runs on OpenVMS, the following processing occurrs:

  1. The Uniface Router waits for incoming requests.

  2. The client connects to the Uniface Router as user Username with password Password.

  3. Username and password are checked against the user authorization file (UAF).

  4. The Uniface Router generates a DCL script file Username.tmp in the directory specified by the logical usysbin, using the userver.template template. The template is a generic DCL script containing macros that are replaced with actual values by the Uniface Router in the username.tmp file. 

  5. The Uniface Router switches the user ID to user Username (unless user Username is also running the Uniface Router). As this user, a new subprocess is created that goes through the login.com of user Username and then runs the generated Username.tmp. This will invoke userver.exe.

  6. The Uniface Server runs and serves the clients requests and will subsequently end.

  7. The output that login.com and Username.tmp generate is available in a log file called userver.log in the home directory of user Username.

![Note icon](../images/note_icon.gif)Note: The Uniface Server starts as a separate process. Make sure that all symbols and logicals, such as database logicals, are set for this process. You can do this in the login.com file or in the userver.template file.

**Related Information**  

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")

userver.template