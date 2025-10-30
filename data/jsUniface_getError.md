[📋 Table of Contents](../toc.md)

---

# getError

Returns a uniface.SyntaxError object for the field, if a syntax error occurred.

Return=Field.getError()

vError = 'Error: ' +  this.getError().exceptionCode + this.getError().message ;

## Return value

Returns a uniface.SyntaxError object for the field in error, or null if no syntax error has occurred. 

## Description

Use the getError function in the OnSyntaxError and OnSyntaxErrorResolved web triggers to access the error number and message of a field syntax error, and the incorrect field value that caused the error via the uniface.SyntaxError object. For more information, see uniface.SyntaxError.

## Example: getError

     webtrigger OnSyntaxError
    scope
       input
    endscope
    
    javascript
      //; this = the current field
      var vError = 'Error: ' +  this.getError().exceptionCode + this.getError().message + '\n' ; 
      vError += 'in field ' + this.getLabel().getValue()  + '\n' ;
      vError += 'The incorrect value is: ' this.getError().valueInError;
    
      alert(vError);
      return true  
    endjavascript

**Related Information**  

Syntax Checking in Dynamic Server Pages

uniface.SyntaxError

OnSyntaxError

OnSyntaxErrorResolved