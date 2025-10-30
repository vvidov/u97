[📋 Table of Contents](../toc.md)

---

# u_condition

Provide a DBMS-independent profile for selection. 

u_condition (Condition) 

## Parameters

Conditionconditional statement used as a retrieve profile; can be a string, a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The string can contain any legal conditional Proc expression, but each operand in the expression cannot contain yet another expression. In addition, if the string contains a Proc status function, for example $fieldmod, that is not allowed in a service or report, that Condition is only allowed in a form. 

## Return Values

For values returned in $status, see read or show, as appropriate. For more information, see [read](read_1.md "Fetch an occurrence of the hitlist.") and [selectdb](selectdb.md "Calculate aggregate values for specified fields in the database.").

Table 1. Values Commonly Returned in $procerror Following the u_condition Clause Value  |  Error constant  |  Meaning   
---|---|---  
-1301  |  <UPROCERR_SYNTAX> |  Syntax error.   
-1302  |  <UPROCERR_SERVICE> |  Function not allowed in service.   
-1303  |  <UPROCERR_REPORT> |  Function not allowed in report.   
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context.   
-1305  |  <UPROCERR_EXPRESSION> |  Expression not allowed.   
-1306  |  <UPROCERR_CONDITION> |  Condition not allowed.   
-1307  |  <UPROCERR_EXTRACTION_EXPR> |  Extraction expression is a condition.   
-1308  |  <UPROCERR_INDIRECTION> |  Indirection followed by brackets.   
-1309  |  <UPROCERR_PARENTHESES> |  Operand followed by parentheses.   
-1310  |  <UPROCERR_BRACKETS> |  Operand followed by square brackets.   
-1311  |  <UPROCERR_UNRESOLVED_OPERAND> |  A field, parameter, or variable could not be found in current context.   
  
## Use

Allowed in all Uniface component types.

## Description

The u_condition clause is used to specify DBMS-independent selection criteria for a read or selectdb statement. Although u_condition is not a statement by itself, it is included here to avoid duplicating the information. u_condition cannot be used with u_where. The u_where and u_condition clauses are very similar. However, the u_condition clause is interpreted at run time, while u_where is interpreted at compilation. 

![Note icon](../images/note_icon.gif)Note:  The SelectionCriteria generated from the u_condition clause are passed to the DBMS driver. This data is limited to 8192 bytes. In addition, a maximum of 45 retrieve profile characters can be entered, including those on the u_condition as well as those entered on the form in a query-by-form action; if the search profile of a single field exceeds 512 bytes, it is truncated to 512 bytes. 

The following example is taken from the Read trigger of an entity service. 

    ; u_condition is interpreted at run-time, so the value
    ; of $uconditions$ provides a variable retrieve profile.
    
    read u_condition($uconditions$)

**Related Information**  

[read](read_1.md "Fetch an occurrence of the hitlist.")

[selectdb](selectdb.md "Calculate aggregate values for specified fields in the database.")

u_where