[📋 Table of Contents](../toc.md)

---

# Defining and Using Panels

Panels are development objects that are used to create toolbars and palettes.

A panel button can invoke a structure editor function or a user-defined operation. Operation buttons can only be used in form panels. Panels can also contain separators and multiple lines.

  1. Choose Editors ► Library ► Panels and select a library. 

  2. Select or create a panel in the appropriate library.

  3. To add buttons that invoke structure editor functions, select it in the Function list and click Add. 

This automatically sets the Message and Glyph properties, which provide the tooltip and icon.

![Tip icon](../images/tip_icon.jpg)Tip: It is recommended that you define fewer than ten functions in a panel.

  4. To add buttons for user-defined operations: 

     1. Select Activate Operation from the Function list.

     2. In the Operation property, specify the name of an operation defined in the component's Operations trigger.

If an operation button refers to an operation that does not exist in its current context, the button is disabled. Operation buttons are not displayed if the panel is used as a pop-up panel.

     3. If you have not yet defined glyphs and messages for the operation buttons, use the Glyphs and Messages buttons to start the respective editors and do so now.

     4. Select a glyph to be diplayed on the button, and the associate message text in Glyph & Message Text.

You can use a Uniface glyph or one of your own glyphs for operation buttons. 

  5. If the panel is to be used as a session panel, set the following properties:

     * Character Attributes
     * View
     * Font Range
  6. To assign a panel to a component:

     1. Select a form or startup shell and choose the desired panel in the Panel, Session Panel, or Pop-up Menu property. 

Only startup shell components can have more than one panel assigned. The property determines whether the panel is a form panel, session panel, or pop-up menu.

     2. Set the Panel Position to determine where the panel appears.

  7. To control the appearance of the panels at runtime, edit the following settings in the initialization file (usys.ini). 

     * [ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.")
     * Panel
     * PanelColor

To define your own color scheme:

     1. Set ButtonStyle=9 (User-defined)

     2. Set the color properties using the Panel setting in the [application] section. 

For readability, this example is formatted over several lines:
    
    ;usys.ini
    [application]
    Panel = upanel(backcolor=#fdfdfd;forecolor=black;forecolorselect=green;
                   backcolorselect=#c0ddfc;bordercolorselect=#3399ff;
                   backcolorfill=gradient)
    
    [upi]
    ButtonStyle=9

## What to Do Next

![Tip icon](../images/tip_icon.jpg)Tip: If the panel is not displayed during testing or deployment, ensure that the assignment file contains a $VARIATION setting the specifies the library that contains the panel.

**Related Information**  

[Defining Glyphs](Define_a_glyph.md "When defining glyphs, you can select a primary and a secondary file.")

[Defining Messages and Help Texts](defineMessagesAndHelpTexts.md "Define messages to create named text blocks that can be used in labels and messages. Define help texts to create large blocks of text that can be displayed in a Uniface help window.")

$VARIATION