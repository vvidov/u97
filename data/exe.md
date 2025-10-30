[📋 Table of Contents](../toc.md)

---

# /exe

Run a form of the Uniface Development Environment. 

/exe Request {Parameters} 

## Parameters

  * RequestUDE component 

  * Parameterscomponent parameters

Table 1. Requests and parameters for use with /exeRequest | Parameters | Action  
---|---|---  
UMAIN |  | Start the Development Environment.  
UEINT  |  {EntityInterfaceTemplate}  |  Start the Define Entity Interface Template form.   
UINTT  |  {FieldInterfaceTemplate}  |  Start the Define Field Interface Template form.   
USYNT  |  {FieldSyntaxTemplate}  |  Start the Define Field Syntax Template form.   
ULAYT  |  {FieldLayoutTemplate}  |  Start the Define Field Layout Template form.   
UFLDT  |  {IGNORED FieldTemplate}  | Start the Define Field Template form. (The first parameter is not used, but must be present.)   
UMESG  |  {MsgID {Library {Language}}}  |  Start the Define Message form.   
UEXTN  |  {Component}  |  Start the Rapid Application Builder.   
UENTE  |  {Component {Model {Entity}}}  |  Start the Define Component Entity form.   
UFLDE  |  {Component {Model {Entity {Field}}}}  |  Start the Define Component Field form.   
ULOAD  | Model Filename | Load CASE definitions from the CIF file Filename. (No form appears.)   
UNLOAD  | Model Filename CIFversion | Unload CASE definitions. (No form appears.) All entities belonging to Model are unloaded to Filename in CIF format.  Specify the CIF format required by using either '1.0' or '2.0' for the parameter CIFversion.   
PIPE  | InputPipe OutputPipe |  Unix: Start Uniface in pipe mode.   
MAIL  | InputMailbox OutputMailbox |  OpenVMS only: Start Uniface in mail mode.   
UCUST  |  {{Param1} {Param2} {Param3} {Param4}}  |  Start the customized form IDFCUST in order to activate specific functionality. Up to four parameters can be applied depending on how the form is to be used, for example: Application Model name, file name and path could be given. However, the request UCUST is passed as the first parameter. The following parameters are converted to uppercase and are passed as parameters 2 through 5 respectively.   
  
## Description

Run the requested form from the Uniface Development Environment. In some cases, the action specified by the parameters is performed without a form actually appearing on the screen. 

These requests are usually used by a 3GL program (for example, a CASE integration program) that needs to call forms of the Uniface Development Environment. 

The relevant system and user preferences are loaded and user permissions are set before the appropriate form is loaded.