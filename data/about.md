[📋 Table of Contents](../toc.md)

---

# $about

Returns information about the current Uniface installation, version, and platform.

$about

## Return Values

Table 1. Information Returned by $about Property |  Description |  Example  
---|---|---  
tag |  Not used |  N/A  
update |  Not used |  N/A  
track |  Full Uniface version number, including the build identifier  |  9.2.01.01  
date |  Build date |  October 04, 2007  
config |  Build configuration identifier |  1004_1  
platform |  Platform compatiblity code, such as WXP, LI9, or AS2. For details, see the Platform Availability Matrix.  |  WXP  
version |  Uniface version number |  9.2.01  
  
## Use

All components.

## Description

The $about function returns an associative list of properties and their values, which describe the current Uniface installation. You can include this information in an About dialog, commonly available from the Help menu of most applications. 

## Example: $about

The following code displays an information dialog with the Uniface version, build, and date.

     ;Detail trigger
    variables
      string vVersion
      string vBuild
      string vBuildDate
    endvariables
    
    getitem/id vVersion $about "version"
    getitem/id vBuild $about "config"
    getitem/id vBuildDate $about "date"
    
    askmess/info "Uniface version: %%vVersion%%% (%%vBuild%%%) %%^Date: %%vBuildDate%%%", "OK"

Figure 1. Information Returned by $about  
![Information message with version information returned by $about](../images/$about.png)