[📋 Table of Contents](../toc.md)

---

# Field-Level Processing

Field-level processing is associated with the current field in the current occurrence. 

Many events at higher levels affect what happens to fields, such as storing or retrieving data from the database. This is normal, but you should not reverse this process in an attempt to influence higher-level processing from the field level. 

You can use field-level trigger to program behavior such as: 

  * Validating the content of modified fields ( Validate Field and Validate Key triggers)

  * Temporarily converting the format of data in a field (Format and Deformat triggers)

  * Encrypting and decrypting data when storing and retrieving data in a database (Encrypt and Decrypt triggers)

  * Respond to user requests, such as pressing a button, moving the cursor into or out of a field, starting to modify a field. In form components, such requests are often handled via structure editor functions. In dynamic server pages, they may be handled as extended triggers.

## Fields in Form Components

In form components, many field-level events are initiated by the user via structure editor functions. They are meant for simple cause-and-effect processing, such as telling Uniface which field is the next to be prompted or which help text to display. Use the Start Modification and Leave Field triggers to check the data in a field as you work. (The Start Modification trigger is activated when a user tries to modify a field, and allows you to test for the first character entered.) 

One of the most useful field-level triggers is the Detail trigger: this is where you handle most of the processing for navigating around different forms. 

![Note icon](../images/note_icon.gif)Note:  Many text editing functions, and all functions for navigation within a field, are meaningless for most widget types except unifields. All functions are valid in character mode, if the context is correct. All functions starting with ^CURSOR are also valid at component level in character mode. 

**Related Information**  

[Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")

Triggers: Standard