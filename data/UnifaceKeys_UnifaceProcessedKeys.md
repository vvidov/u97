[📋 Table of Contents](../toc.md)

---

# UnifaceKeys 

Comma-separated list of keys and key combinations to be handled by Uniface rather than the HTML or OCX.

Attribute |  Value  
---|---  
Physical Property Name| UnifaceKeys  
Property Type| string  
Dynamic?| Yes  
Default value| None  
Value  |  Description   
---|---  
DefaultKeys |  Default keys are redirected to and processed by Uniface. For more information, see Default Keys.  
Keys |  Uniface list of keys to be handled by Uniface rather than the widget. Each key or combination of keys has the format: {Modifier{+ | - } }Character Modifier is Shift, Alt, or Ctrl. You can include them with the plus (+), minus (-), or space character. Keys and modifiers are case-insensitive and have the same spelling as those in the .ini file.   
  
## Description

For most Uniface widgets, Uniface always handles the keyboard input. However, some widgets have their own interfaces for handling some keys, and these are not always predictable. For example: 

  * OCX Containerthe widget can host many different OCX controls, each having its own way of dealing with the keyboard

  * HTML widgetthe widget can host many different HTML pages, and the HTML and JavaScript inside the page may do its own keyboard processing.

You can use the UnifaceKeys property to define which keystrokes Uniface should intercept. 

## Default Keys

When the value DefaultKeys is specified, the following keys are handled by Uniface:

  * Ctrl+Letter (uppercase or lowercase) combinations: `[Ctrl+a]` through `[Ctrl+Z]`

  * Function keys `[F1]` through `[F12]`, optionally combined with `[Shift]` or `[Alt]` (but not `[Ctrl]`)

  * `[Esc]`, optionally combined with `[Shift]` or `[Alt]` (but not `[Ctrl]`)

  * `[Tab]`, optionally combined with `[Shift]` or `[Alt]` (but not `[Ctrl]`). 

Inclusion of the `[Tab]` key in the default keys depends on the widget. For the OCX widget, it is included in the if the WantTab property is False (the default). For the HTML widget, it is not included in the default keys. 

## Example: Setting in Proc

     $properties(OCX)="UnifaceKeys=Tab,ctrl+Z"

     $properties(HTML)="UnifaceKeys=defaultkeys,Tab,shift tab"

## Applies To

  * [HTML Widget](HtmlWidget.md "The HTML widget renders HTML code \(including HTML, CSS, and JavaScript\) or a web page \(when the field value is a URL prefixed by an ampersand \(&).")
  * [OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.")

**Related Information**  

WantTab