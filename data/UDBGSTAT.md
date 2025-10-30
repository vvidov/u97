[📋 Table of Contents](../toc.md)

---

# Error Context

Displays the contents of $procerrorcontext whenever a Proc error occurs ($procerror< 0). 

The Error Context window shows the context of only the latest Proc error. 

## Fields

  * Topic

  * Description

**Subtopics**

  * Topic  
Displays the topic items of the latest Proc error, that is, the constant parts of $procerrorcontext. 
  * Description  
Displays a short description of each topic item of the Proc error. This description is the variable part of the $procerrorcontext associative list. 

**Related Information**  

[$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.")

[$procerror](procerror.md "Return the reason for an error in Proc execution.")