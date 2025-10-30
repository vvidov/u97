[📋 Table of Contents](../toc.md)

---

# Java Applet Support

A Uniface component can also be activated from an applet in an HTML page. Because of applet security restrictions, applets are not allowed to access properties; applets that call in to Uniface must go through the RMI handler. That means an RMI server has to be started, which will start Uniface, before the applets can access Uniface. 

![Note icon](../images/note_icon.gif)Note:  Both the HTML page and the Java applet must be run from the Web server. If the HTML page is running on a Web server and the applet is loading from the file system, applets do not run. If they did run, there would be a property access violation, because the applet is not from the same source as the HTML page. 

![Note icon](../images/note_icon.gif)Note:  Java applets are supported only for Sun Microsystems Java, because it supports RMI, while Microsoft Java does not support RMI. 

The illustration shows the applet-to-Uniface architecture: 

Figure 1. Uniface Support for Java Applets via RMI  
![Graphical content.](../images/unisupprmi.jpg)

The applet locates the desired component and requests the RMI server to create a new instance of the component. The RMI protocol then sets up the necessary proxies for the component instance. 

The communication between the HTML document and the applet is handled by a suitable scripting language, such as JavaScript. 

## Embedding applets in HTML documents

Applets can be embedded in an HTML document with the applet tag: 

    <APPLET
    CODE = "AverageApplet.class"
    ARCHIVE = "Average.jar"
    NAME = "AverageApplet"
    WIDTH = 2
    HEIGHT = 2
    HSPACE = 0
    VSPACE = 0
    ALIGN = middle
    >
    </APPLET>

The applet takes attributes in the <applet> tag and parameters in the <param> tag. The attributes and their meanings are listed in the table: 

Table 1. Java applet attributes Attribute  |  Meaning   
---|---  
code |  The class name of the applet.   
archive |  The applet and its classes are packaged in a .jar file for quick loading.   
name |  The name the applet will be known by to the JavScript.   
width |  Width must be a non-zero value, even if the applet is invisible.   
height |  Height must be a non-zero value, even if the applet is invisible.   
mayscript |  This attribute is required as the applet has to store values back into parameter array.   
  
The attributes parameters and their meanings are listed in the table: 

Table 2. Java applet parameters Parameter  |  Meaning   
---|---  
ServerPort |  The port to which the RMI server listens. For security reasons, the RMI server must run on the same system in which the HTML document resides.   
ComponentName |  Name of component.   
  
## Applet methods

The main JavaScript-visible method provided by the applet is activate. There are two implementations for this method: 

  * One implementation takes two parametersthe operation name and a parameter array, similar to the other components that are part of the Java call-in. This implementation requires the browser to provide the Netscape-compliant JSObject classes. 

  * The other implementation does not require these classes, but requires much more effort from the JavaScript programmer.