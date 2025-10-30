[📋 Table of Contents](../toc.md)

---

# Defining Labels

If you need to change the text of non-attached labels dynamically, define them as transparent hyperlinks rather than labels. For more information, see [Using Transparent Hyperlinks as Labels](definingLabelsAsHyperlinks.md).

  1. Click the label icon in the tool palette and draw it on the component canvas.

  2. Define the label text. To open the dialog. you can:

     * Double-click the label.

     * From the pop-up menu, choose Label ► Label Text.

     1. To define an access key, precede the letter to be used with a percent sign (%). If you want to include a percent sign in the label, enter a pair of percent signs (%%). 

     2. To use a language-specific text, use the $text Proc function. Do not use leading or trailing characters when using $text in labels, as this can lead to incorrect text formatting.

  3. Optionally, specify the label font, alignment, repetition, or other label properties. 

From the pop-up menu, choose Label and then the apropriate property. 

If you define multiple occurrences of an entity, you can specify how Uniface should handle labels in the repeated occurrences. The choices are:

     * Do not repeat (the default)

     * Repeat

     * Repeat if not empty

A label does not have to be attached to a field for repetition to work, but for best results, you should use attached labels. 

  4. Optionally, attach a label to a component field. You can:

     * Draw the label directly next to or overlapping the field, leaving no spaces.

     * Select the label and choose Rename from the pop-up menu.

  5. Optionally, edit the default label properties in the .ini file.

Use the following line: .L=ulabel(transparency=on;labelfont=label) 

  6. To dynamically change the text of labels, you can:

     1. Use the $labelproperties Proc function for attached labels. For example:
            
            ;Execute trigger
            show
            $labelproperties (FULLNAME) = "text=Employee Name"
            edit

![Note icon](../images/note_icon.gif)Note: $labelproperties does not work with non-attached labels.

     2. Use the $text Proc function to specify a language-specific text, such as a different spelling for American or British audiences, or a translated label for multilingual applications.

For example, the message text NAME can be defined as Name for the English language variation and Nom for a French version. By specifying the following for the label, the appropriate text will be displayed:

$text(NAME)

**Related Information**  

Labels

Label

[$labelproperties](labelproperties.md "Get and set the text of an attached label.")

[$text](text.md "Return the text of a message or help text.")