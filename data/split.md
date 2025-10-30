[📋 Table of Contents](../toc.md)

---

# $split

Split a string. 

Return=$split(Source, StartPos, SearchFor{, LeftPart{, RightPart}})

## Parameters

  * Sourcestring which needs to be split. 

  * StartPosposition in Source where the search needs to start. 

  * SearchForsubstring to find; can be a constant string or a syntax string. 

  * LeftPartleft part of the split. 

  * RightPartright part of the split. 

## Return Values

Position of the substring within the string. 

## Example: $split

     variables
        string vFieldname
        string vField, vEntity
        numeric vStatus
    endVariables
    
    vFieldname = "Field.entity"
    
    ; $status = $split(Source, StartPos, SearchFor{, LeftPart{, RightPart}})
    
    vStatus = $split(vFieldname, 1, ".",vField, vEntity)
    
    ; vStatus = 6
    ; vField = "Field"
    ; vEntity = "entity"