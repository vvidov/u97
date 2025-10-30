[📋 Table of Contents](../toc.md)

---

# HTML Widget

The HTML widget renders HTML code (including HTML, CSS, and JavaScript) or a web page (when the field value is a URL prefixed by an ampersand (&). 

Table 1. Summary Logical Widget Name: |  HTML  
---|---  
Physical Widget Definition: |  uhtml  
Standard Triggers: |  None   
Extended Triggers: |  loadError All other triggers are user-defined, and only if Use Extended Triggers is true.  
Widget Operations: |  loadHTML, loadURL , JS:Function For more information, see Widget Operations.  
Supported in Grid? |  No  
  
## Widget Properties

Table 2. HTML Widget Properties  Property  |  Physical Name |  Dynamic?  
---|---|---  
[3-D Effect](3D_3DEffect.md "Indicates whether a 3D effect is applied to a frame around the widget at run time.") |  3D |  Yes  
[Frame](FRAME_Frame.md "Determines whether a border is displayed around the widget at run time.") |  Frame |  Yes  
[Use Extended Triggers](ExtendedTriggers_UseExtendedTriggers.md "Determines whether extended triggers can be fired by the widget.") |  ExtendedTriggers |  Yes   
[Enable JavaScript](EnableJavaScript.md "Specify whether JavaScript is allowed to be executed in the widget.") |  EnableJavaSCript |  No  
Use Field Value |  UseFieldValue |  Yes   
[Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") |  Attach |  Yes  
[Base URL](BaseURL.md "Specify the base URL used to find the related resources of the HTML widget.") |  BaseURL |  Yes  
Label Font |  LabelFont |  Yes  
|  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.") |  Yes  
|  [GFPRendering](GFPRendering.md "Use this property to control whether the web page content is rendered in the Paint Tableau.") |  No  
|  PopupRect |  Yes   
|  UnifaceKeys |  Yes   
  
## Description

The HTML widget enables you to embed HTML 5 or a complete web page in a Uniface form and have the Uniface application interact with them. Using widget operations and interactive triggers, you can create a rich, interactive experience that is suitable for many purposes, such as embedding application help, adding social media interactions, or embedding your own limited web browser in the application.

## Restrictions

The HTML widget makes use of HTML rendering and JavaScript execution provided by the Chromium Embedded Framework (CEF3). Additional functionality may be inherited from Chromium, but it can be changed or removed without notice, and is not maintained or supported by Uniface. 

For the current version of CEF3 used by Uniface, see the Platform Availability Matrix. 

For information about functionality provided in the CEF3 project, consult the chromiumembedded and CEF forum web sites.

Note the following:

  * With the exception of Gold key combinations that use the plus `[+]` key in the numeric keypad, keyboard input is passed to the widget rather than being handled by Uniface. This is because the HTML and JavaScript inside the page may do its own keyboard processing. To define a list of keys that Uniface, rather than the widget, should handle, set the UnifaceKeys property. For more information, see Gold and Tab Keys in the HTML Widget.

  * The HTML widget does not perform security checks, so it can open an HTTPS URL without performing any SSL certificate checks. 

![Important icon](../images/caution_icon.jpg)Important: When using the HTML widget to display external web sites or web pages, you are responsible for ensuring the security of the application. For more information, see Web Security Guidelines. 

  * Running the HTML widget automatically switches the Data Execution Protection Policy (DEP) on, which may affect the ability of Uniface to run (older) third-party components such as OCX controls and COM components. For more information, see [Data Execution Protection](applicationIntegration_009CD5B3F776C189066DCE14445019CD.html#concept_009CD5B3F776C189066DCE14445019CD__section_6726AF0688D24D2A8F6DD9404DEBA08A).

  * The performance of a form that contains many HTML widgets may suffer because of the number of rendering engines that must be started. To improve performance, you can adjust the number of renderers that can stay active and be reused by setting the CefRendererCache initialization setting. For more information, see [CefRendererCache](CefRendererCache.md "Specify the number of HTML renderers to remain active and available for reuse in a form component containing many HTML widgets."). 

## Gold and Tab Keys in the HTML Widget

In the HTML widget, most keyboard input is handled by the widget's embedded renderer rather than by Uniface. As a result:

  * Gold key combinations are intercepted and handled as Uniface keys, when the plus `[+]` key in the numeric keypad is used as the Gold key. All other keystrokes are passed on to the widget for handling. For example, `[Gold+M]` will display the message frame, but `[Ctrl+M]` will not.

  * Tab and (Shift+Tab) keys are used to navigate to HTML elements that can have focus. This in contrast to other Uniface widgets, where the Tab key is used to navigate between Uniface fields. Tab and Shift-Tab navigate to the next or previous field in the following circumstances: 

    * When the HTML element with focus is the last one in the HTML (based on tab index), and the user tries to move the focus to the next element on the page, the ^NEXT_FIELD macro is executed. 

    * Whenf the HTML element with focus is the first one in the HTML (based on tab index), and the user tries to set focus to the previous element (usually by pressing `[Shift+Tab]`), the ^PREV_FIELD macro is executed.

If you want the widget to accept the Ctrl key combinations to activate Uniface macros and structure editor functions, you can use the UnifaceKeys property to define the keys that should be redirected. You can also add the Tab key to navigate between fields. For more information, see UnifaceKeys.

##  HTML Values

By default, the field value is rendered as HTML code, so "some text" is treated as if it were "<html><body>some text</body></html>". The value could also be an HTML snippet, a complete web page, or JavaScript. For example:

     ; Execute trigger
    F_HTML = "<H2>Uniface Web Sites</h2> <ul>%\
    <li>uniface.info</li>%\
    <li>
    <li>training.uniface.com</li> %\
    </ul>"
    edit

![Tip icon](../images/tip_icon.jpg)Tip: The line continuation marker ensures that a long string is readable but correctly interpreted by Uniface. 

Figure 1. HTML Loaded in HTML Widget  
![HTML widget displaying HTML string](../images/htmlWidget_HTML.png)

##  URL Values

To display a web page in the widget, the value must be a URL, prefixed by an ampersand (&). For example:

     F_HTML = "&uniface.com"

The value is rendered as if it were  At run time the specified web page is loaded into the widget. 

Figure 2. URL Loaded in HTML Widget  
![Web page displayed in HTML widget](../images/htmlWidget_URL.png)

## Widget Operations

The HTML widget has widget operations that can be called in Proc to manipulate the contents of the HTML widget, without changing the field's value. To call these functions, clear the Use Field Value property (UseFieldValue=false) and use the following Proc instruction:

$fieldhandle(Field)->$widgetoperation(WidgetOperation,Params)

For more information, see [$widgetoperation](widgetoperation.md "Activates a widget operation of the references widget.").

The HTML widget has the following widget operations:

  * loadHTMLload the specified HTML code into the HTML widget, without changing the field value

**Syntax:** $fieldhandle (Field)->$widgetoperation(loadHTML", "HtmlCode")

  * loadURLload the web page of the specified URL into the HTML widget, without changing the field value

**Syntax:** $fieldhandle (Field)->$widgetoperation("loadURL", "URL")

  * JS:Functioncall a JavaScript function in the HTML widget content

**Syntax:** $fieldhandle (Field)->$widgetoperation("JS:Function",Params)

![Note icon](../images/note_icon.gif)Note: When using $widgetoperation to call a JavaScript function in the HTML widget with parameters, the data is mapped and translated to a JavaScript object type. However, since Java and Uniface data types are quite different, this may result in lost information. For more information, see Data Type Mapping Between Uniface and JavaScript.

## Example: Loading Content Without Changing the Value

You can use the loadHTML and loadURL widget operations to change the widget content. For example:

     $fieldproperties(F_HTML) = "UseFieldValue=false"
    
    $fieldhandle(F_HTML)->$widgetoperation("loadHTML", "<html>some text</html>")  
    ; or 
    ; $fieldhandle(F_HTML)->$widgetoperation("loadURL",")

## Executing a JavaScript Function in the HTML Widget

The content of the HTML widget can include JavaScript functions. These can be accessed from Proc using:

$fieldhandle (Field)->$widgetoperation("JS:Function",Params)

For example, the HTML widget contains the following JavaScript, which displays some provided text:

     <script language=javascript>
    function addText(id, text) {
        document.getElementById(id).innerHTML = text;
    }
    </script>

In Proc, you can execute this code as follows:

     $fieldhandle(F_HTML)->$widgetoperation("JS:addText", "status", "In progress")

## Defining and Calling Interactive Triggers

The HTML widget supports user-defined interactive triggers that can be called from JavaScript in the widget content. This is possible only if the Use Extended Triggers property is selected (ExtendedTriggers=true). In this case, you can write JavaScript functions that call these triggers by addressing the window.unifaceTriggers JavaScript object.

![Note icon](../images/note_icon.gif)Note: Calls to interactive triggers are asynchronous, so you cannot define interactive triggers with OUT or INOUT parameters, or return values.

For example, you can define a trigger with one parameter:

     trigger selectColor
    params
      string pColor : IN 
    endparams
       ... <do something>
    end

For example, to call the interactive trigger selectColor with one parameter, the widget could contain the following JavaScript:

     <script language="javascript">
    window.unifaceTriggers('selectColor', 'red');
    </script>

**Subtopics**

  * [Effect of Widget Operations in Multi-Occurrence Lists](widgetoperation_MultiOccExample.md)  
Using widget operations to address widgets in a multi-occurrence list can result in a discrepancy between the data displayed in the widget and the actual occurrences.

**Related Information**  

[$fieldhandle](fieldhandle.md "Return a partner handle to the widget that is currently bound to the specified field of the current occurrence.")

[$widgetoperation](widgetoperation.md "Activates a widget operation of the references widget.")