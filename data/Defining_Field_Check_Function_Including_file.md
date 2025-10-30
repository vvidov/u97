[📋 Table of Contents](../toc.md)

---

# Substituting Proc Functions and Including Files in Static Server Pages

You can use the <x-subst> tag to substitute some Proc functions ($formtitle, $putmess and $text) or include files on a static server page.

Functions and included files are normally defined in the <head> of a server page using the Source edit mode. You can also define them inside the <body> tag.

To substitute a function or include a file:

  1. In the Server Page Layout Editor, position the cursor in the <head> or the <body> tag.

  2. Choose Insert ► Subst from the menu.

The XSubst Properties dialog appears.

  3. Choose the desired substitution type, and specify the corresponding item in the Name.

     * Functionselect the Proc function from the list. For more information, see <x-subst type="function">.

     * Include fileenter the file name to include. For more information, see <x-subst type="inclFile">.

  4. Click OK.

**Related Information**  

<x-subst>