[📋 Table of Contents](../toc.md)

---

# [help]

The [help] section specifies the files to be used when online help is requested (by the help Proc statement) within the Development Environment, within displayed messages, or from a Uniface application. 

## Settings

  * [Default](DEFAULT.md "Specifies the file to be used when online help is requested within Uniface. If no help file is specified, no help is available.")

  * [Messages](MESSAGES.md "Specifies the file to be used when online help is requested on displayed messages. If no help file is specified, no help is available.")

  * [HtmlHelp](HTMLHELP.md "For applications deployed on Windows, specifies whether the native online help is HTML-based or WinHelp.")

    [help]
    default=myapp.hlp
    messages=appmessages.hlp

**Related Information**  

[Implementing Online Help](implementingOnlineHelp.md "How you call online help from Uniface depends on the format of the help file.")