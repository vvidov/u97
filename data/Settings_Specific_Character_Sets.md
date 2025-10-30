[📋 Table of Contents](../toc.md)

---

# Settings for Specific Character Sets

You can specify the layout orientation of the application. This is important for the bidirectional character sets such as Arabic and Hebrew. To use Japanese Gaiji characters, use $GAIJI setting. Use $NLS_SORT_ORDER to select the sorting order for a double-byte character set.

Table 1. Assignment Settings for RTL Character Sets Setting |  Description  
---|---  
[$RTL_APPLICATION](RTL_APPLICATION.md "Set the orientation of the application, its forms, fields, and reports in test mode and at deployment.") |  Specify the layout orientation of forms and menus during deployment.  
[$RTL_FIELDS](RTL_FIELDS.md "Set the position of the cursor in the field at deployment. For right-to-left applications only.") |  Specify the layout orientation of fields during deployment.  
[$NO_UNIFIELDS](NO_UNIFIELDS.md "Replace all unifields with edit boxes.") |  Replace unifield by an edit box because $rtl_field=on cannot be applied to a unifield.  
[$RTL_PRINTING](RTL_PRINTING.md "Determine processing required when printing right-to-left fields.") |  If the printer cannot handle right-to-left printing, use $rtl_printing.  
  
Table 2. Settings for Double-Byte Character Sets Setting |  Type |  Description  
---|---|---  
[$GAIJI](GAIJI.md "Allow the use of Japanese Gaiji characters.") |  Assignment |  Set $GAIJI to _True_ to enable Gaiji characters. The Uniface 8 setting $DOUBLE_WIDTH = 8 is equivalent to the Uniface 9 setting $GAIJI = _True_.  
[$NLS_SORT_ORDER](NLS_SORT_ORDER.md "Specify the default sequencing rules used when sorting strings, or reading string data from the database with the order by clause.") |  Assignment |  Determine how the Proc statement sort and sort/list order data during sorting.  
[AutoImeOpen](AUTOIMEOPEN.md "Enable the Input Method Editor \(IME\) for string fields for which the input mode has not been explicitly defined \(by the field syntax YIME \(IME on\) or NIME \(IME off\)\).") |  Initialization |  If AUTOIMEOPEN is _on_ , the IME is switched to the language-specific input mode, for example Hiragana, when the focus moves to a string field. To select an Input Method mode for an individual string field, use field syntax YIME or NIME. For more information, see Field Syntax Shorthand.  
[AutoImeGold](AUTOIMEGOLD.md "Controls whether the language-specific input mode in the Input Method Editor \(IME\) is disabled when the GOLD key is used.") |  Initialization |  If AUTOIMEGOLD is _on_ , the IME is switched to direct input mode when the GOLD key is used. Once the complete GOLD key sequence has been entered, the IME is returned to its previous state.