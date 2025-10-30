[📋 Table of Contents](../toc.md)

---

# ValRep List Syntax

A ValRep list is an associative list that defines the allowed values of a field, and their representation in a widget. 

Value1{=Representation1};Value2=Representation2...

## Arguments

  * Valuevalue of the field. Maximum of 289 bytes.

![Note icon](../images/note_icon.gif)Note: Although it is possible for a value of up to 511 bytes to be stored, validation fails for values larger than 289 bytes.

  * _Representation_ visible representation of the fields value. If no representation is given, the actual field value is used instead. In some cases, it can contain a sublist consisting of an image and text. See Images in ValRep Lists.

  * ;subfield separator (by default, GOLD ;). 

## Description

$valrep and $fieldvalrep can be used to set or read a widgets ValRep list. 

## Empty String Values

To define an item in a ValRep list as a NULL value, leave the Value field for that item empty. You can represent NULL values in lists as text strings or as empty items.

To show a NULL value as a text string in a list, leave the Value field empty and provide the appropriate text in the corresponding Representation field. For example, if you want users to see a NULL value represented as the text "None" in a list box, enter `None` in the Representation field and leave the corresponding Value field empty.

Test for NULL values by testing for an empty string (""). Uniface tests for values in Value fields, not for values in Representation fields.

## Escaping Separators

The colon (:), percentage (%), and equal (=) signs are not allowed as ordinary characters in the Value part of a ValRep list. 

Any equals sign (=) defined in the Value or Representation must be preceded by a percent sign and any subfield separator must be preceded by the retrieve profile used for logical NOT (GOLD !).

For example, in the following ValRep list: 

     C%:\me\you\them=Path 1;C%:\you\me\them=Path 2;C%:\them\us=Path 3;C%:\nowhere=Path 4

The Value C:\nowhere is represented by Path 4. 

Percentage signs are allowed in Value if they are followed by another character that is not an equal sign or colon. For example: 

     34% or worse=FAIL;mark %= 35% exactly=RE-SIT EXAM;36% or better=PASS

## Images in ValRep Lists

Although it is common to use text in ValRep lists in list box, drop-down list, and TabEx widgets, it is also possible to use images (files or glyphs) in the Representation. 

To display an image in the Representation of each item, use GOLD! (exclamation mark) after the image name: 

@Image | ^Glyph! : Text

For example, the following Proc code produces a list showing the Uniface icons (although the list has been abbreviated) :

     putitem/id vList, "a",  "^U7_ENTANA !Initial Data (Entities)"
    putitem/id vList, "b",  "^U7_DTDSTD !DTDs"
    putitem/id vList, "c",  "^U7_FRMSTD !Startup Shells"
    ...
    
    $fieldvalrep(listbox)=vList

![Graphical content.](../images/lisboxWithGlyphs.jpg)

Each Representation consists of a glyph and text. 

To define a ValRep item that contains only an image, with no text, use a percent sign (%) after the GOLD !. For example:

     $fieldvalrep(ListBox)="@mail.png!%;@calendar.png!%;contacts.png!%"

![Note icon](../images/note_icon.gif)Note: 

Images are not displayed when a dynamic drop-down list does not have the focus.

Images in ValRep are not supported by Grid widget fields.

## Spin Button ValRep

For spin buttons, Value is expressed as Minimum:Maximum

  * Minimumlowest value allowed for the field. 

  * Maximumhighest value allowed for the field. 

No subfield separator is used for spin box ValReps, as a single Minimum : Maximum  item is required. 

**Related Information**  

[Associative Lists](associativeLists.md "Each item in an associative list consists of a pair of associated values separated by an equal sign \(=\), such as a property and its value, or a value and its representation.")

[$valrep](valrep.md "Return or set the ValRep used by a widget for a field.")

[$fieldvalrep](fieldvalrep.md "Return or set the associative \(ValRep\) list for an instance of a field.")