[📋 Table of Contents](../toc.md)

---

# /whr

Copy selected occurrences 

/whr=Occurrence

/whr= {"}Field 1 ObjectSpec 1{; Field n ObjectSpecn} {"}

## Used With

[/cpy](cpy.md "Copy data from one DBMS to another.")

## Parameters

  * Occurrenceoccurrence specification with the following syntax:

{"}Select 1{; Select 2; ...; Selectn}{"} 

  * Selectselect clause with the following syntax: 

Field ObjectSpec

  * Fieldname of a field in the source entity. 

  * ObjectSpecstring specifying the objects to be copied. This is analogous to entering retrieve profiles in the fields of the Export Utility in the Uniface Development Environment. However, It is not necessary to use the GOLD character for the profile characters in a Select clause of the /whr subswitch. 

## Description

Use the /whr subswitch with /cpy to select the occurrences or Repository objects to be copied from Source to Target. When you use /whr, Source cannot be a file. 

Separate the Select clauses with semicolons (;). The quotations marks surrounding the Select clauses are optional, but are suggested to ensure that characters that have special meaning to the operating system are properly interpreted. A maximum of 512 bytes is allowed. Although this limit is imposed by Uniface, different operating systems can impose their own limits that might be smaller. 

Queries are made on the internal format of the data, without considering any external formatting, such as display formats of the fields. 

![Note icon](../images/note_icon.gif)Note:  If the field data type is Date, the value must be within double quotes. For example /whr="DATEFLD="20000101""

## Specifying Repository Objects

When copying objects from the Repository, the /whr switch becomes a bit more complex. Objects such as startup shells, forms, templates, and so on have elements in several different tables of the Repository. Each of these elements must be copied from their respective tables to have a complete copy of the object. The Select clause differs depending on the objects being copied and the tables they are copied from. For example, when copying to an XML file, you can either create a separate XML file for each command, or use the /apf switch before /whr in each command to append the copied information to an existing XML file. The following table displays, for each object, the Repository sources that must be queried and the query-by-form clauses that must be used: 

Table 1. Copying Objects From the Repository Using /whr= Source |  Query-by-form clause  
---|---  
_Startup shells:_  
UAPPL.DICT  |  ULABEL=StartupShellName  
UAPLFRM.DICT  |  ULABEL=StartupShellName  
UAPLLST.DICT  |  U_APPLNAME=StartupShellName  
UXGROUP.DICT  |  UFORM=StartupShellName  
UXFIELD.DICT  |  UFORM=StartupShellName  
_Forms, services, or reports:_  
UFORM.DICT  |  ULABEL=ComponentName; UINHERIT=F; UTRANSACT=Code  where Code  is 0 for Form, 1 for Service, or 2 for Report.   
UXGROUP.DICT  |  UFORM=ComponentName  
UXFIELD.DICT  |  UFORM=ComponentName  
UXREGS.DICT  |  U_FORMLIB=ComponentName  
_Form, service, or report templates:_  
UFORM.DICT  |  ULABEL=ComponentName; UINHERIT=T; UTRANSACT=Code  where Code  is 0 for Form, 1 for Service, or 2 for Report.   
UXGROUP.DICT  |  UFORM=ComponentTemplateName  
UXFIELD.DICT  |  UFORM=ComponentTemplateName  
UXREGS.DICT  |  U_FORMLIB=ComponentTemplateName  
USOURCE.DICT  |  USUB=I; ULAN=P; UVAR=ComponentTemplateName  
_Signatures:_  
USSPEC.DICT  |  USPECNAM=ComponentName  
USOPER.DICT  |  USPECNAM=ComponentName  
USPARM.DICT  |  USPECNAM=ComponentName  
USIMPL.DICT  |  UIMPLNAM=ComponentName  
USIOPER.DICT  |  UIMPLNAM=ComponentName  
USIPARM.DICT  |  UIMPLNAM=ComponentName  
USLINK.DICT  |  USPECNAMCAL=ComponentName  
USILINK.DICT  |  USPECNAMCAL=ComponentName  
USUBS.DICT  |  USUBSYSTEM=SubsystemName  
USSPEC.DICT  |  USUBSYSTEM=SubsystemName  
USKEYWD.DICT  |  ULITKWDNAM=KeywordName  
USIMPKW.DICT  |  UIMPLNAM=ComponentName  
USSPCKW.DICT  |  USPECNAM=ComponentName  
_Application Models with super- and subentities, fields, relationships, keys, and DTDs:_  
UCSCH.DICT  |  U_VLAB=ModelName  
UCTABLE.DICT  |  U_VLAB=ModelName; U_TLAB=SuperEntityName  
UCGROUP.DICT  |  U_VLAB=ModelName; U_TLAB=SuperEntityName U_GLAB=SubEntityName  
UCFIELD.DICT  |  U_VLAB=ModelName; U_TLAB=SuperEntityName U_FLAB=FieldName  
UCRELSH.DICT  |  U_GLAB=_OneEntityName _; U_VLAB=OneEntityModelName; U_RGLAB=ManyEntityName; U_RVLAB=ManyEntityModelName  
UCKEY.DICT  |  U_VLAB=ModelName; U_TLAB=SuperEntityName  
UCDTYP.DICT  |  UMODELNAME=ModelName; UDTDNAME=DTDName  
_Entity interface templates:_  
UGGIF.DICT  |  U_MLAB=EntityInterfaceTemplateName  
_Field interface templates:_  
UGFIF.DICT  |  U_MLAB=FieldInterfaceTemplateName  
_Field syntax templates:_  
UGFSYN.DICT  |  U_MLAB=FieldSyntaxTemplateName  
_Field layout templates:_  
UGFLAY.DICT  |  U_MLAB=FieldLayoutTemplateName  
_Field templates:_  
UTPLFLD.DICT  |  TEMPLATENAME=FieldTemplateName  
_Global Procs:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; ULABEL=ProcName; USUB=P; ULAN=P   
_Include Procs:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; UCLABEL=ProcName; USUB=I; ULAN=P   
_Global constants:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; ULABEL=DEFPARAM; USUB=I; ULAN=P   
_Device translation tables:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; UCLABEL=TableName; USUB=D; ULAN=T  
_Keyboard translation tables:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; UCLABEL=TableName; USUB=T; ULAN=T  
_Panels:_ |    
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; UCLABEL=TableName; USUB=C; ULAN=C  
_Messages:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; UCLABEL=MessageName; USUB=M; MSGTYP=M  
_Help texts:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
USOURCE.DICT  |  UVAR=LibraryName; UCLABEL=MessageName; USUB=M; MSGTYP=H  
_Global variables:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
UGREGS.DICT  |  U_FORMLIB=LibraryName; U_NAME=VariableName  
_Glyphs:_  
ULIBR.DICT  |  ULIBRARY=LibraryName  
UGLYPH.DICT  |  UCVAR=LibraryName; UCLABEL=GlyphName  
  
## Escaping Profile Characters

On the command line, it is not possible to enter wildcards and profile characters using the GOLD key. Instead, characters such as *, =, and & are converted to Uniface profile characters to allow clauses such as >=a&<=b.

If you need to search for one of these characters as a literal, you need to preceed the character with %%. For example, the following command copies occurrences where PK = 'a=b':

     /cpy /whr=PK=a%%=b

For example, to copy all occurrences where the value in the field FAVORITE_VEGETABLE is between mushroom and onion, use this /whr subswitch: 

     /whr="favorite_vegetable>=mushroom&<=onion"

In a query-by-form request, to select all occurrences where FAVORITE_VEGETABLE is onion or FAVORITE_FRUIT is peach, enter =onion in one field and |peach in the other. To copy the same occurrences, use the following /whr subswitch: 

     /whr="FAVORITE_VEGETABLE=onion;FAVORITE_FRUIT|peach"