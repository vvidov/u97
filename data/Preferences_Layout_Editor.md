[📋 Table of Contents](../toc.md)

---

# Setting Preferences for the Server Page Layout Editor

To set preferences for the Server Page Layout Editor:

  1. In the Server Page Layout Editor, choose Tools ► Preferences

The Options window is displayed.

  2. Set the General settings as desired.

Preference |  Description  
---|---  
Maintain table layout when inserting or deleting cells |  Preserve the table's layout (that is, keep it in a rectangular shape) by adding cells where needed. If you clear this option, when you delete one or more cells, the Layout Editor removes the cell border as well, which can result in a table with empty spaces, or an outline that appears irregular due to an uneven number of cells.  
Use CSS styles instead of HTML elements and attributes |  Enable the use of Cascading Style Sheet (CSS) formatting in your server pages. If selected, the Layout Editor generates HTML 4.01 formatting with CSS inline styles for elements. If cleared, theLayout Editor generates HTML 4.01 formatting, but does not use CSS styles. Compared to HTML, HTML with CSS formatting is more portable, more maintainable, and more compatible when viewed with different browsers. If you select this preference and then edit a server page created without CSS, the Layout Editorr replaces the edited elements with CSS styles. If you enable CSS styles, you can choose a text highlight color for selected text using the text highlight color button on the Format toolbar. You can also choose a color background for any element on the page. (These features are not available if this preference is not enabled.)  
  
  3. Click the Fonts icon and set the font preferences

Table 1. Font Preferences Preference |  Description  
---|---  
Fonts for |  Character set to use. For example, to set default fonts for the Western (Roman) character set, choose Western.  
Proportional |  Font type for proportional text; can be
     * serif (such as Times New Roman) 
     * sans-serif (such as Arial).   
Size (pixels) |  Font size to use for proportional text in pixels.  
Serif Sans-serif Cursive FantasyMonospace |  Font to use for the indicated font family. You can also change the size for Monospace fonts.  
Minimum font size |  Setting a minimum font size can be helpful when editing pages with very small fonts which would be hard to read if this option is not set.  
Allow Documents to use other fonts |  Enables the document to use other fonts than those specified, for example, if the user has set other fonts in the browser preferences.  
Display Resolution |  Normally 96 dpi. You can set it to one of the predefined options, for example, 72 dpi, or 96 dpi or set it manually using the Other... option.  
  
  4. Click the Advanced icon and set the advanced preferences.

Table 2. Advanced Preferences Preference |  Description  
---|---  
Markup |  Choose the HTML version and DTD to used for the markup. By default Uniface uses HTML 4 Transitional.  
Behavior of the return key |  Return in a paragraph always creates new paragraph creates a new paragraph if you hit the Return key while typing in a paragraph. Otherwise, <br> tags are added for carriage returns.  
Real-time spellcheck |  Underline misspelled words enables the built-in spell checker to underline misspelled words. This gives you a visual clue to recheck the spellings.  
Special Characters |  Choose which special characters are coded as entities. 
     * Output the following characters as character entity references Only & < > ' and non-breakable whitespace The above and Latin-1 letters HTML 4 special charactersall characters having an entity equivalence in the HTML 4.0 specification Use &#..; notation for all non-ASCII character
     * Don't encode '>' outside of attribute values
     * Don't encode special characters in attribute values