[📋 Table of Contents](../toc.md)

---

# <x-subst type="function">

XHTML placeholder that is replaced by the value of the specified function; one of $usp_formtitle, $putmess, or $text.

<x-subst type="function" name="AllowedProcFunction"> Content </x-subst>  

Example: <x-subst type="function" name="$text (IDString)"> $text( IDString) </x-subst>

## Arguments

  * AllowedProcFunctionname of the function containing the value to be substituted; can be:

    * $usp_formtitlesets the server page title using the value of $formtitle
    * $putmessdisplay the contents of the message frame
    * $textdisplay labels with $text
  * IDStringID of the label text to be substituted

## $usp_formtitle

The layout of a static server page typically contains the following element specifying the initial server page title: 

    <x-subst type="function" name="$usp_formtitle">
      <title>$usp_formtitle </title>
    </x-subst>

When webgen parses the layout, it replaces the <x-subst> tags by: 

     <title>ServerPageTitle</title>

where ServerPageTitle  is the current value of $formtitle. This title is displayed in the browser tab displaying the USP

## $text

When using function substitution with $text, the current value of the function $text (_IDString_) is substituted for labels with "$text (_IDString_)" as their contents. 

**Related Information**  

[Substituting Proc Functions and Including Files in Static Server Pages](Defining_Field_Check_Function_Including_file.md "You can use the <x-subst> tag to substitute some Proc functions \($formtitle, $putmess and $text\) or include files on a static server page.")

[$text](text.md "Return the text of a message or help text.")

[$putmess](putmess.md "Return or set the contents of the message frame.")

[webgen](webgen.md "Generate an XHTML document from the layout definition and the component definition of a static server page.")