[📋 Table of Contents](../toc.md)

---

# Module

Name of the Proc module

For a new breakpoint, enter the name of the Proc module in which you want to set the breakpoint. The name must have a format suitable for the module type:

  * OperationsoOperationName

  * Form triggerstFormTriggerAbbreviation

  * Other triggerstn\TriggerAbbreviation, where n is a sequential number assigned by the Proc compiler

  * Global and local Proc modulesmModuleName

Table 1. Trigger Name Abbreviations  Abbreviation  |  Trigger  |  Level   
---|---|---  
ACPT  |  <Accept> |  Component   
AIO  |  <Add/Insert Occurrence> |  Entity   
APPL  |  Application Execute  |  Application   
ASYN  |  Asynchronous Interrupt  |  Application   
ASYS  |  Asynchronous Interrupt  |  Component   
CLR  |  <Clear> |  Component   
DECR  |  Decrypt  |  Field   
DEFE |  Defines  |  Entity  
DEFF |  Defines |  Field  
DEFN |  Defines |  Component  
DELE  |  Delete  |  Entity   
DFMT  |  Deformat  |  Field   
DLUP  |  Delete Up  |  Entity   
DTLE  |  <Detail> |  Entity   
DTLF  |  <Detail> |  Field   
ECOP |  Collection Operations |  Entity  
ENCR  |  Encrypt  |  Field   
EOOP |  Occurrence Operations |  Entity  
ERAS  |  <Erase> |  Component   
ERRE  |  On Error  |  Entity   
ERRF  |  On Error  |  Field   
EXEC  |  Execute  |  Component   
FGF  |  Field Gets Focus  |  Field   
FMT  |  Format  |  Field   
FRGF  |  Form Gets Focus  |  Component   
FRLF  |  Form Loses Focus  |  Component   
FXTG |  Extended Triggers |  Field  
GTST |  Get State |  Component   
HLPE  |  <Help> |  Entity   
HLPF  |  <Help> |  Field   
LFLD  |  Leave Field  |  Field   
LMK  |  Leave Modified Key  |  Entity   
LMO  |  Leave Modified Occurrence  |  Entity   
LOCK  |  Lock  |  Entity   
LPME  |  Local Proc Modules  |  Entity   
LPMF  |  Local Proc Modules  |  Field   
LPMX  |  Local Proc Modules  |  Component   
LPO  |  Leave Printed Occurrence  |  Entity   
MNUA  |  <Menu> |  Application   
MNUE  |  <Menu> |  Entity   
MNUF  |  <Menu> |  Field   
MNUS  |  <Menu> |  Component   
NFLD  |  <Next Field> |  Field   
OGF 1 |  Frame Gets Focus  |  Header, trailer, and break frame   
OGF  |  Occurrence Gets Focus  |  Entity   
OPER  |  Operations  |  Component   
OPTN  |  Option  |  Menu item   
PDIS  |  Predisplay  |  Menu item   
PREP |  Pre Request |  Application   
PRLO |  Pre Load Occurrence |  Entity  
PRSO |  Pre Save Occurrence |  Entity  
PFLD  |  <Previous Field> |  Field   
PRNT  |  <Print> |  Component   
PSLO |  Post Load Occurrence |  Entity  
PSSO |  Post Save Occurrence |  Entity  
PSTP |  Post Request |  Application   
PULA  |  <Pulldown> |  Application   
PULS  |  <Pulldown> |  Component   
QUIT  |  <Quit> |  Component   
READ  |  Read  |  Entity   
RETR  |  <Retrieve> |  Component   
RETS  |  <Retrieve Sequential> |  Component   
RMO  |  <Remove Occurrence> |  Entity   
SMOD  |  Start Modification  |  Field   
STOR  |  <Store> |  Component   
STST |  Set State |  Component   
SWIT  |  Switch Keyboard  |  Application   
UKYA  |  <User Key> |  Application   
UKYS  |  <User Key> |  Component   
VALC  |  Value Changed  |  Field   
VLDF  |  Validate Field  |  Field   
VLDK  |  Validate Key  |  Entity   
VLDO  |  Validate Occurrence  |  Entity   
WRIT  |  Write  |  Entity   
WRUP  |  Write Up  |  Entity   

____________________

1|  This abbreviation is not shown in the Uniface Debugger, but is shown in Proc code listings.   
---|---