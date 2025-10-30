[📋 Table of Contents](../toc.md)

---

# Differences Between Uniface 9.4 GA and Uniface 9.4 CR

Uniface 9.4.01 introduces some changes compared with the controlled release. 

Table 1. What's New in Uniface 9.4 Since Uniface 9.4 CRFeature | Description | Details  
---|---|---  
New Proc functions | New functions enable you to tailor the data sent to and from dynamic a server based on the type of request or response. These functions are used in the Get State and Set State triggers. |  [$webrequesttype](webrequesttype.md "Returns a value indicating the type of request from the browser.") [$webresponsetype](webresponsetype.md "Returns a value indicating the response expected by the browser for the current DSP component instance.")  
Default Proc has changed | The new Proc functions work on component level and not on request level. The default code for DSPs has changed as a result.  | [Get State](Get_State.md "Location for handling component-specific preprocessing.") [Set State](Set_State.md "Location for handling component-specific postprocessing.")  

**Related Information**  

[Differences Between Uniface 9.4 CR and Uniface 9.4 Beta](u94crDifferencesWithBeta.md "The Uniface 9.4 Controlled Release introduces a number of changes in the way RIA functionality is implemented. If you were a beta tester, you need to be aware of the changes between the beta and controlled release versions.")