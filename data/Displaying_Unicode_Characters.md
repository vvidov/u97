[📋 Table of Contents](../toc.md)

---

# Displaying Unicode Characters

Unicode characters can be displayed only on GUI platforms. The GUI deployment environment needs to have the correct Unicode font to display the Unicode characters.

For a stand-alone application, the Unicode font specified in the [screen] section of the .ini file must be installed in the Microsoft Windows.

If your application contains Unicode characters in the form titles, menu items and tool tips, the correct Unicode font needs to be set for the corresponding items in the Display Properties of the Windows. For more information, see [Configuring for Unicode](Configuring_for_Unicode.md "To use Unicode in Uniface development and deployment, Unicode character fonts and input methods must be installed and Uniface must be correctly configured."). 

If the writing and reading direction of the language is from right to left such as Arabic and Hebrew, special assignment settings are needed. For more information, see Settings for Specific Character Sets.

For a web application, the browser should be able to display Unicode. If the characters do not appear correctly, you can check whether or not the encoding of your browser is Unicode. For example, the browser is Microsoft Internet Explorer. From the main menu, go to View > Encoding, and select Unicode.

The browser's encoding should be switched automatically to Unicode through the web configuration using the DEFAULTENCODING setting. For more information, see [DEFAULTENCODING](DEFAULTENCODING.md "Specifies the default encoding used for converting inbound and outbound HTML.").