[📋 Table of Contents](../toc.md)

---

# $CUROCC_VIDEO

Enable highlighting of current occurrence in all form components. 

$CUROCC_VIDEO

## Defaults

Assignment file: |  client assignment files  
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

Setting $CUROCC_VIDEO causes the current occurrence in _all_ form components of the application to be highlighted, using the default video attributes defined with $DEF_CUROCC_VIDEO. This has the same effect as executing the following Proc instruction for each form: 

     curoccvideo "*","DEF"

## Example: Using $CUROCC_VIDEO

     [SETTINGS]
    $CUROCC_VIDEO

**Related Information**  

$DEF_CUROCC_VIDEO

[$curoccvideo](curoccvideo.md "Set or return the video properties for fields of the current occurrence.")

[curoccvideo](curoccvideo_1.md "Set the video properties for fields of the current occurrence.")