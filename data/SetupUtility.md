[📋 Table of Contents](../toc.md)

---

# Setup Utility

The Setup utility enables you configure a Uniface application to your local environment and preferences. It makes it possible to change selected initialization settings in usys.ini without restarting the application.

To display the Setup utility, click the Uniface icon in the application title bar to display the application menu, and then choose Setup. 

Figure 1. Uniface Setup Utility  
![Uniface Setup Utility](../images/setupUtility.png)

Each tab contains a group of related properties, in most cases from the same file section.

Table 1. Setup Utility Tabs  Tab  |  Setting  |  Initialization Setting |  More Information  
---|---|---|---  
User |  User  
Password |  User  
Password |  [Name](NAME.md "Specifies the user name with which a user logs on.")  
[Password](PASSWORD.md "Specifies the password with which a user logs on.")  
Colors |  Foreground  
Background |  Normal  
Bright  
Blink  
BrightBlink |  [[background] and [foreground]](_BACKGROUND__and__FOREGROUND__4C7B9C44AE4AAE5ACDFF3972FA952352.html "The \[background\] and \[foreground\] sections determine how Uniface video attributes are mapped to Uniface index colors. Each section defines four sets of eight colors, each specified as an RGB \(red, green, or blue\) value.")  
Bright  
Blink |  Bright  
Blink |  [[colors]](_colors_3ECE79154D494E19BD9882E0C7E2C808.html "The \[colors\] section of usys.ini contains settings that determine whether bright and blink video attributes are set when using Uniface index colors.")  
Use Microsoft Windows color scheme for color NO  
Widget Color Zero equal to Color=No |  SystemColors  
ColorZero |  SystemColors  
[ColorZero](COLORZERO.md "Enables the use of default system colors as the foreground and background colors for objects on forms.")  
Toolbar |  Show Character Set  
Show Font List  
Show Style Buttons  
Show View Buttons  
Show Window List and Controls  
|  CharSets  
fontlist  
StyleButtons  
ViewToggle  
MdiControls |  [[toolbar]](_TOOLBAR__E3CDA5BCDE31E2D8271CF29F58232625.html "The \[toolbar\] section controls the content of the Uniface toolbar. This is available for all Uniface client/server applications. All settings in this section are automatically updated by Uniface whenever it terminates.")  
Toolbar and panel button style  
Toolbar and panel color |  ButtonStyle  
PanelColor |  [ButtonStyle](BUTTONSTYLE.md "Specifies a style for the appearance of buttons and borders in the Uniface toolbar and panels.")  
[PanelColor](PANELCOLOR.md "Determines the background color of panels.")  
Fonts |  Screen Fonts  
Button Font  
Shift Font  
Printer Fonts |  Font0  
ButtonFont  
ShiftFont |  [[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.")  
Miscellaneous |  Button Spacing  
Button Type  
Panel Type |  ButtonSpacing  
ButtonType  
PanelType |  [ButtonSpacing](BUTTONSPACING.md "Determines the number of pixels between adjacent buttons on a panel.")  
[ButtonType](BUTTONTYPE.md "Specifies the type of button on session and component panels.")  
[PanelType](PANELTYPE.md "Enables or disables the session panel, and controls its position.")  
Message  
Transcript  
Debug |  MsgLines  
TransLines  
DebugLinse |  [MsgLines](MSGLINES.md "The number of messages remembered by the message \(status\) line.")  
TransLines  
[DebugLines](DEBUGLINES.md "The number of lines remembered by the list box in the Proc Debugger.")  
Entity Frames  
Field Frames  
Focus Flash  
Line Spacing |  FrameType  
TextFrame  
FocusFlash  
LineSpace |  [FrameType](FRAMETYPE.md "The type of graphic used to draw frames on components.")  
TextFrame  
Sound Enabled |  Sound |  Sound  
Advanced |  Minimum Resource Level  
Auto Maximize  
Async GUI  
|  MinResource  
AutoMaximize  
AsyncGui  
|  [MinResource](MINRESOURCE.md "The percentage of system resources that Uniface should try to leave available to other applications.")  
[AutoMaximize](AUTOMAXIMIZE.md "Controls whether forms are automatically maximized when they do not fit in the application window. This setting also controls whether a form that was previously maximized is maximized again when it is run again.")  
[AsynchGui](ASYNCHGUI.md "Improve form appearance for applications using widgets with large ValRep lists.")  
Printer |  Printers  
Print Preview  
Print transparent background when Color set to No  
|  LogPrinter  
PreviewZoom  
ColorNo  
|  [[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.")  
State |  Delete current layout geometry  
Keep form layout geometry  
Include layout geometry for tab forms  
|  Not stored  
History  
SaveTabForm  
|  [History](HISTORY.md "Specifies whether form layout information is stored in the Registry.")  
[SaveContainedForm](SAVECONTAINEDFORM.md "Determines whether the layout of contained forms is saved from one session to the next.")  
Editor |  Color  
Tab Size  
|  Code elements  
TabSize  
|  [[procbox]](_procbox_AAC4BE0A7A8F4C88992E076A996EEAA2.html "The \[procbox\] section of usys.ini enables you to configure the colors and tab size used in text editors such as the Proc Editor and Source layout editor for server pages.")