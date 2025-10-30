[📋 Table of Contents](../toc.md)

---

# Cascading Style Sheets

Cascading Style Sheets (CSS) allow you to define a consistent layout across the pages of your Web application by using a single (.css) file. 

The advantage of using one file containing all the style definitions of your application is comparable to using the Uniface Repositoryit is a central place where all the definitions are stored, bringing inheritance to all the pages using these definitions. 

![Note icon](../images/note_icon.gif)Note:  You can also use the <STYLE> tag inside the header of the skeleton to write locally-defined style definitions. 

You can apply style information using style sheets at various levels, allowing multiple styles to be cascaded. 

The default Cascading Style Sheet for Application level style definitions is: 

<link rel="stylesheet" type="text/css" href=".../css/applic.css">

You can decide to use these default style sheet reference, alter or delete it, or create your own style sheet references. 

You can define classes in the style sheet and use these classes to dynamically change the look and feel of the style sheet. When you have defined your style sheet, you can create a template for reuse. 

![Caution icon](../images/caution_icon.jpg)Caution:

Not all style sheets are supported by all browsers. Some browsers select the sections of the style sheet files with which they are compatible. It is therefore recommended that you test your style sheets for browser compatibility.