[📋 Table of Contents](../toc.md)

---

# <x-subst type="inclFile">

XHTML placeholder that is replaced by the contents of a specified HTML or JavaScript file.

<x-subst type="inclFile" name="FileName"> Content </x-subst>

## Arguments

  * FileNamename of the HTML or JavaScript file containing the contents to be substituted

  * ContentXHTML that does not contain the <x-subst> tags.

## Description

The <x-subst type="inclFile"> element enables external files to be included in the HTML. This can be a file containing standard, reusable content, such as page headers and footers, or sections of JavaScript functionality. 

You can improve the performance of very large server pages by breaking them up into a number of smaller files. These are then assembled by a master server page which contains only <x-subst> elements for all the files to be included.

**Related Information**  

[Substituting Proc Functions and Including Files in Static Server Pages](Defining_Field_Check_Function_Including_file.md "You can use the <x-subst> tag to substitute some Proc functions \($formtitle, $putmess and $text\) or include files on a static server page.")

[webgen](webgen.md "Generate an XHTML document from the layout definition and the component definition of a static server page.")