[📋 Table of Contents](../toc.md)

---

# Uniface 9.1: Deprecated Proc

Proc instructions that Uniface intends to discontinue are labeled _Deprecated_. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an _obsolete concept_ or uses _old syntax_. 

  * Proc instructions using old syntax are supported but no longer promoted, meaning that they are not highlighted in the Proc Editor and are not documented. The Proc compiler issues an information message when it encounters Proc of this type. Uniface will fix bugs if customers request them but will not change such instructions proactively.

  * Proc instructions based on obsolete features are supported, but the documentation directs customers to the new concept. Uniface will fix bugs if customers request them and may make changes proactively, if required. 

Table 1. Deprecated Proc  Deprecated Proc |  Preferred Proc |  Reason   
---|---|---  
abs |  [$abs](abs.md "Return the absolute value of X \(|X|\).") |  Old syntax  
acos |  [$acos](acos.md "Return the arc cosine of X.") |  Old syntax  
asin |  [$asin](asin.md "Return the arc sine of X.") |  Old syntax  
atan |  [$atan](atan.md "Return the arc tangent of X.") |  Old syntax  
concat |  [$concat](concat.md "Concatenate up to 5 strings.") |  Old syntax  
condition |  [$condition](condition.md "Return the result of evaluating a conditional expression.") |  Old syntax  
cos |  [$cos](cos.md "Return the cosine of X.") |  Old syntax  
curocc_video |  [curoccvideo](curoccvideo_1.md "Set the video properties for fields of the current occurrence.") [$curoccvideo](curoccvideo.md "Set or return the video properties for fields of the current occurrence.") |  Old syntax  
delete_instance |  [deleteinstance](deleteinstance.md "Deletes an instance of a component.") |  Old syntax  
display_length |  displaylength [$displaylength](displaylength.md "Return the display length of a String when displayed in the system character set.") |  Old syntax  
e |  $e |  Old syntax  
exp |  $exp |  Old syntax  
exp10 |  [$exp10](exp10.md "Return the base 10 exponential of X \(10X\).") |  Old syntax  
fact |  $fact |  Old syntax  
field_syntax |  [fieldsyntax](fieldsyntax.md "Set the syntax attributes of the specified field.") [$fieldsyntax](fieldsyntax.md "Set or return the syntax attributes of the specified field.") |  Old syntax  
field_video |  [fieldvideo](fieldvideo.md "Sets the video attributes of the specified field.") [$fieldvideo](fieldvideo.md "Return or set the video attributes of the specified field.") |  Old syntax  
file_dump |  filedump lfiledump |  Old syntax  
file_load |  fileload lfileload |  Old syntax  
frac |  $frac |  Old syntax  
idpart |  $idpart |  Old syntax  
int |  $int |  Old syntax  
item |  $item |  Old syntax  
log |  $log |  Old syntax  
log10 |  $log10 |  Old syntax  
ltrim |  [$ltrim](ltrim.md "Left trim a string following a pattern.") |  Old syntax  
new_instance |  newinstance |  Old syntax  
$outer |  [$entinfo](entinfo.md "Return information about an entity.") |  Old syntax  
perform |  [activate](activate.md "Starts an operation on a specified component.") |  Obsolete feature  
pi |  $pi |  Old syntax  
power |  $power |  Old syntax  
pragma |  None |  Obsolete feature.  Use [Call-Out to 3GL](Call_out_to_3GL_Intro.md "You can call out to 3GL functions from Proc using the activate statement. The 3GL functions called could be your own functions, functions in existing libraries \(legacy code\), or even functions in operating system libraries.")  
print_break |  printbreak |  Old syntax  
replace |  [$replace](replace.md "Search and replace a substring of a string. The search and replace is case-sensitive.") |  Old syntax  
rtrim |  [$rtrim](rtirm.md "Right trim a string following a pattern.") |  Old syntax  
run |  [activate](activate.md "Starts an operation on a specified component.") |  Obsolete feature  
scan |  [$scan](scan.md "Find a substring within a string.") |  Old syntax  
sendmessage |  [activate](activate.md "Starts an operation on a specified component.") |  Old syntax  
sin |  $sin |  Old syntax  
split |  [$split](split.md "Split a string.") |  Old syntax  
sqrt |  $sqrt |  Old syntax  
strip_attributes |  stripattributes [$stripattributes](stripattributes.md "Return the result of removing character attributes, frames, and rulers from String.") |  Old syntax  
tan |  $tan |  Old syntax  
$time |  [$clock](clock.md "Return the system time or convert the argument to the Time data type.") |  Old syntax  
typed |  $typed |  Old syntax  
valuepart |  $valuepart |  Old syntax  

**Related Information**  

Uniface 9.6: Changes in Proc

Uniface 9.5: Changes in Proc

Uniface 9.4: Changes in Proc

Uniface 9.3: Changes in Proc

Uniface 9.2: Changes in Proc

[Uniface 9.1: Changes in Proc](ChangesInProc9101.md "New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.")