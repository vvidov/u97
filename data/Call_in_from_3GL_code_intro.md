[📋 Table of Contents](../toc.md)

---

# Call-In From 3GL

_Call-in from 3GL_ is the Uniface terminology for executing Uniface components from 3GL code, which could be either a stand-alone 3GL program, or a 3GL function that is called from Uniface with perform or activate.

There are two ways to do call-in from 3GL:

  * Using the unifbeg and urun functions. Using this method, it is only possible to run a form or service via the EXEC operation; there is no possibility to call specific operations, pass parameters, or execute remotely. For more information, see [Call-In Using unifbeg and urun](Callin_using_UNIFBEG_and_URUN.md "The simplest way of calling a Uniface component from 3GL code is to use the 3GL functions unifbeg, urun, and unifend.")..

  * Using the functions from the Uniface Call-in API. Using this method, you can instantiate forms, services, and reports, and call operations in these instances, using return values and input/output parameters. The collection of available call-in functions is commonly referred to as the Call-in API. This method was introduced in Uniface V7 and makes full use of the capabilities of activate. For more information, see [Call-In Using the Call-In API](Callin_using_the_Callin_API.md "The preferred way of calling Uniface components from 3GL is by using the Uniface 3GL Call-in API, which is the collection of call-in functions related to activate.")..

**Subtopics**

  * [Call-In Using unifbeg and urun](Callin_using_UNIFBEG_and_URUN.md)  
The simplest way of calling a Uniface component from 3GL code is to use the 3GL functions unifbeg, urun, and unifend. 
  * [Call-In Using the Call-In API](Callin_using_the_Callin_API.md)  
The preferred way of calling Uniface components from 3GL is by using the Uniface 3GL Call-in API, which is the collection of call-in functions related to activate.
  * Using Call-In Stubs  
You can generate call-in stub code for a 4GL service rather tha doing this manually.
  * Using the u3gl Program  
The u3gl program is a pre-linked executable that calls a specified function in a specified shared library. 
  * [Call-In API Return Codes](Call_in_API_return_codes_Intro.md)  
Codes that can possibly be returned by functions from the 3GL call-in API are consistent with the values returned by the Proc function $procerror, unless noted otherwise. 

**Related Information**  

[Call-In](Call_in.md "Non-Uniface environments can call in to Uniface components. All communication is passed to the Uniface components, making it possible to create and delete instances of the Uniface components, invoke their operations, and pass data to and from the components")