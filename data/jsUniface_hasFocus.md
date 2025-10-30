[📋 Table of Contents](../toc.md)

---

# hasFocus

Returns true if the field's HTML input widget has focus. 

Return = Field.hasFocus()

## Arguments

None

## Return Value

Returns true if the field has focus, or false if its does not.

## Description

This function can only be used with HTML widgets in a Dynamic Server Page. It is not applicable to Dojo widgets.

## Example: Using hasFocus

In the following example, hasFocus is used to check whether the current field has focus. 

     ; at Field level
    webtrigger onchange
    scope
       input
    endscope
    javascript
        this.focus();
        if (this.hasFocus()) {
            alert('Has the Focus');
        }
    endjavascript
    end