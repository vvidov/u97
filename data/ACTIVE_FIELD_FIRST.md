[📋 Table of Contents](../toc.md)

---

# $ACTIVE_FIELD_FIRST

Enable the video attributes defined by $ACTIVE_FIELD to take precedence over those set by $fieldvideo and fieldvideo.

$ACTIVE_FIELD_FIRST {=} true | false

## Defaults

Assignment file: |  client assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  false  
  
## Description

By default, video attributes set with the Proc instruction $fieldvideo or fieldvideo override the attributes set by $ACTIVE_FIELD. 

To have $ACTIVE_FIELD take precedence, set the $ACTIVE_FIELD_FIRST assignment setting to true. 

**Related Information**  

Video Attributes

$ACTIVE_FIELD