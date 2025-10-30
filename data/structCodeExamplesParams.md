[📋 Table of Contents](../toc.md)

---

# Example: Structs as Parameters

This example consists of four entries that demonstrate how references to a Struct created in one entry or operation are passed to another using IN, OUT or INOUT parameters. 

The struct data type can be used for parameters in Proc entries and operations.

When Struct parameters are passed between entries or partner operations, it is not the Struct that is passed, but a reference to it. When they are passed to public operations, they are passed by value. For more information, see Struct Parameters.

## 1\. STRUCT_AS_PARAMS

The STRUCT_AS_PARAMS entry sets up the example, performs the calls to the other entries, and examines the result of the calls.

     entry STRUCT_AS_PARAMS
    variables
      struct vStructAsIn
      struct vStructAsOut
      struct vStructPitFall
    endvariables
    
    ; Display entry header in the message frame
      call printHeader("STRUCT_AS_PARAMS") 
     
    ; Create the Struct              
      ![Reference to callout number 1](../images/zzCallout1.png) vStructAsIn = $newstruct             
    
    ; ----- Calling STRUCT_PARAMS_IN_DO ----- 
    ; Entry STRUCT_PARAMS_IN_DO manipulates the Struct and returns 
    ; without passing anything back.
    
    ; Examine the Struct before calling STRUCT_PARAMS_IN_DO
      putmess "(Empty) Struct before call to entry STRUCT_PARAMS_IN_DO:"
      putmess vStructAsIn->$dbgstring      
    
    ; Pass the Struct to entry STRUCT_PARAMS_IN_DO
      ![Reference to callout number 2](../images/zzCallout2.png) call STRUCT_PARAMS_IN_DO(vStructAsIn) 
    
    ; Examine the result
      putmess "vStructAsIn after entry call:"
      ![Reference to callout number 3](../images/zzCallout3.png) putmess vStructAsIn->$dbgstring       
    
    ; ----- Calling STRUCT_PARAMS_OUT_DO -----
    ; Entry STRUCT_PARAMS_OUT_DO creates a Struct passes it back 
    ; as an OUT parameter
    
    ; Display the Struct referenced by vStructAsOut
      putmess "(Uninitialized, unassigned) Struct before entry call:"
      ![Reference to callout number 4](../images/zzCallout4.png) putmess "  vStructAsOut->$dbgstring returns an empty string: %\
       %%(vStructAsOut->$dbgstring)%%%"  
    
      ![Reference to callout number 5](../images/zzCallout5.png) call STRUCT_PARAMS_OUT_DO(vStructAsOut) 
    
      ; Examine the Struct
      putmess "vStructAsOut after entry call:"
      ![Reference to callout number 6](../images/zzCallout6.png) putmess vStructAsOut->$dbgstring   
    
    ; ----- Calling STRUCT_PARAMS_PITFALL -----
    ; Problem: Call an entry with struct vStructPitFall IN parameter 
    ;          before creating a Struct 
    
    ; Solution #1: Explicitly create a Struct here:
    ; vStructPitFall = $newstruct   
    
     ![Reference to callout number 7](../images/zzCallout7.png) call STRUCT_PARAMS_PITFALL_DO(vStructPitFall)
    
    ; Examine the result
        putmess "Struct manipulations done by the called module are not visible"
        putmess "if the Struct is (1)not created in the calling module, or is "
        putmess "(2)not returned by the called module."
        putmess "  vStructPitFall->$dbgstring:  %%(vStructPitFall->$dbgstring)%%%"
     
    end ;- entry STRUCT_AS_PARAMS

![Callout number 1](../images/zzCallout1.png)|  The Struct variable vStructAsIn is created as an empty Struct.

     (Empty) Struct before call to entry STRUCT_PARAMS_IN_DO:
      [] = ""  
  
---|---  
![Callout number 2](../images/zzCallout2.png)|  In calling the entry STRUCT_PARAMS_IN_DO, the Struct is passed as a parameter.   
![Callout number 3](../images/zzCallout3.png)|  Entry STRUCT_PARAMS_IN_DO manipulates the Struct and returns without passing anything back. However, the entry STRUCT_AS_PARAMS references the same Struct and can therefore examine the result. 

     vStructAsIn after entry call:     [] = ""
         [aValue] = "1111"  
  
![Callout number 4](../images/zzCallout4.png)|  The Struct variable vStructAsOut is not initialized or assigned, so it returns an empty string, not an empty Struct.   
![Callout number 5](../images/zzCallout5.png)|  In calling the entry STRUCT_PARAMS_OUT_DO, the (empty) variable vStructAsOut is passed as a parameter.   
![Callout number 6](../images/zzCallout6.png)|  The entry STRUCT_PARAMS_OUT_DO creates a Struct and passes a reference to the Struct it just created in its OUT parameter.  The variable vStructAsOut now contains the Struct created and returned as a parameter by STRUCT_PARAMS_OUT_DO:

       vStructAsOut after entry call:      []
          [aValue] = "2222"  
  
![Callout number 7](../images/zzCallout7.png)|  When passing a Struct parameter, the Struct must be created by the module that passes the Struct. This sample provides two solutions in the commentsSolution #1 is in the calling entry, Solution #2 is in the called entry.  
![Callout number 8](../images/zzCallout8.png)|  This implicitly creates the Struct if it does not already exist. In calling entry STRUCT_PARAMS_PITFALL_DO, the Struct variable vStructPitFall has not been initialized.  
![Callout number 9](../images/zzCallout9.png)|  As a result, Struct manipulations done by the called function are not visible:

        Struct manipulations done by the called module are not visible
        if the Struct is (1)not created in the calling module, or is 
        (2)not returned by the called module.
        vStructPitFall->$dbgstring:

However, if either Solution #1 or #2 has been applied, the result is visible: 

       Struct manipulations done by the called module are not visible
        if the Struct is (1)not created in the calling module, or is 
        (2)not returned by the called module.
        vStructPitFall->$dbgstring:   []
         [aValue] = "3333"

## 2\. STRUCT_PARAMS_IN_DO

The entry STRUCT_PARAMS_IN_DO takes a Struct as IN parameter and sets its value.

     entry STRUCT_PARAMS_IN_DO
    params
      struct pStruct: IN      
    endparams
    
      pStruct->aValue = "1111"
    
    end ;- entry STRUCT_PARAMS_IN_DO

## 3\. STRUCT_PARAMS_OUT_DO

The entry STRUCT_PARAMS_OUT_DO creates a Struct and passes it back as an OUT parameter

     entry STRUCT_PARAMS_OUT_DO
    params
      struct pStruct: OUT
    endparams
    
    ; Create a Struct with one member.
    ![Reference to callout number 1](../images/zzCallout1.png)  pStruct = $newstruct     
      pStruct->aValue = "2222"
    
    end ;- entry STRUCT_PARAMS_OUT_DO

![Callout number 1](../images/zzCallout1.png)|  This instruction is redundant. If it is omitted, the next statement, which assigns a value to the struct variable, implicitly creates the Struct.  
---|---  
  
## 4\. STRUCT_PARAMS_PITFALL_DO

The entry STRUCT_PARAMS_PITFALL_DO takes a Struct as IN parameter and sets its value. It demonstrates how to avoid the pitfall of forgetting to create a Struct before passing a reference to that Struct to another entry.

If no Struct is provided in the IN parameter, as Struct is implicitly created when a value is assigned to the parameter. Because the calling module (STRUCTS_AS_PARAMS) did not create the Struct, it cannot access it after it has been created by STRUCT_PARAMS_PITFALL_DO .

Two solutions are provided in the comments of the STRUCTS_AS_PARAMS and STRUCT_PARAMS_PITFALL_DO: 

  * Solution #1: Create the Struct in the calling entry STRUCTS_AS_PARAMS

  * Solution #2: Use INOUT parameters in the called entry STRUCT_PARAMS_PITFALL_DO.

     entry STRUCT_PARAMS_PITFALL_DO
    params
      struct pStruct : IN
      ; Solution #2: Use INOUT parameters
      ; struct pStruct : INOUT
    endparams
    
      ; Add a member to the Struct (which is implicitly created if it doesn't exist)
      pStruct->aValue = "3333" 
      
    end ;- entry STRUCT_PARAMS_PITFALL_DO