[📋 Table of Contents](../toc.md)

---

# HtmlHelp

For applications deployed on Windows, specifies whether the native online help is HTML-based or WinHelp. 

HtmlHelp=TRUE | FALSE

Default value:  |  TRUE  
---|---  
File section:  |  [[help]](_HELP__4488E42E1729C7C7D6AA30C67E157DE1.html "The \[help\] section specifies the files to be used when online help is requested \(by the help Proc statement\) within the Development Environment, within displayed messages, or from a Uniface application.")  
  
## Description

The Proc help statement is used to call online help, either in the form of Uniface help texts or a (now obsolete) WinHelp (.hlp) files. By default, Uniface opens the default Web browser and tries to load the named help topic with an .htm extension. If the files does not exist, it retries with an .html extension. 

If HtmlHelp is set to false, it looks for files with the .hlp extension.

    [help]
    HtmlHelp=TRUE

Given the following Proc, Uniface first looks for the file UUEXTN20.HTM. If it does not find it, it looks for UUEXTN20.HTML. 

    help /topic "UUEXTN20"

**Related Information**  

[help](helpnative.md "Display help information, either a Uniface help message or information from the native help system \(HTML page or WinHelp\).")