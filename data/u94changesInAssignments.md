[📋 Table of Contents](../toc.md)

---

# Uniface 9.4: Changes in Assignment Settings

A number of changes have been made to assignment settings. 

Table 1. New Assignment Settings and SectionsAssignment Setting or Section | Description  
---|---  
[$JSON_INDENT](JSON_INDENT.md "Format JSON output with indents to make it more readable.") | Formats JSON output with indents to make it more readable.   
[$JSON_SHOWNAMES](JSON_SHOWNAMES.md "Show fully qualified names in JSON streams as extra attributes of fields and entities.") | Shows the fully-qualified name of each entity and field in a JSON stream, instead of just the ID.   
[$NLS_CASE](NLS_CASE.md "Set the default behavior for case conversion when using $uppercase and $lowercase.") | Specifies the default behavior when switching case using $uppercase and $lowercase; overrides the behavior specified by $NLS_LOCALE  
[$NLS_FORMAT](NLS_FORMAT.md "Set the default behavior for displaying data of type Number, Float, Date, Time, and Datetime.") | Specifies the default behavior when formatting or parsing numeric, floating point, date, time, and datetime data; overrides the behavior specified by $NLS_LOCALE  
[$NLS_INTERNAL_TIME](NLS_INTERNAL_TIME.md "Specify whether to use Coordinated Universal Time \(UTC+00:00\) as the internal time zone.") | Specifies the default internal time and display behavior.   
[$NLS_LOCALE](NLS_LOCALE.md "Set the default locale \(language and country\), or set locale-based processing off, for the application.") | Specifies the default locale (country and region) and controls whether locale-related rules are applied when displaying, sorting, and parsing numeric, floating point, date, time, and datetime data  
[$NLS_TIME_ZONE](NLS_TIME_ZONE.md "Specify the external time zone to use for returning, formatting, parsing, storing, retrieving, or exchanging date and time data.") | Specifies the default time zone and controls the data returned by $clock, $date, and $datim  
[$USP_NED_TEXTAREA](USP_NED_TEXTAREA.md "Specifies how to render the TextArea control for a non-editable field \(NED\) in static server pages.") | Specifies how to render the TextArea control for a non-editable field (NED) in static server pages.  Since Uniface 9, it is rendered as a TextArea HTML control with the readonly attribute. Prior to Uniface 9, it was rendered as plain text in the HTML layout.   
  
Table 2. Changed Assignment SettingsAssignment Setting or Section | Description  
---|---  
[$NLS_SORT_ORDER](NLS_SORT_ORDER.md "Specify the default sequencing rules used when sorting strings, or reading string data from the database with the order by clause.") | New sort order settings have been added.   

**Related Information**  

Uniface 9.5: Changes in Assignment Settings

[Uniface 9.3: Changes in Assignment Settings](u93changesInAssignments.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.2: Changes in Assignment Settings](u9201changesInAssignments.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.1: Changes in Assignment Settings](U9101AssignmentSettingsChanges.md "A number of changes have been made to assignment files and sections.")