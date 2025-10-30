[📋 Table of Contents](../toc.md)

---

# Setup

Determines whether the Uniface Setup utility is available from the system menu in the title bar. 

setup=Undefined | True | False

Value  |  Description  
---|---  
""  |  Undefined. Use default.  
True |  The Uniface Setup utility is available from the system menu  
False |  The Uniface Setup utility is not available from the system menu  
  
## Usage

Dependencies: The System Menu property must be True.

## Description

The Setup utility enables you configure a Uniface application to your local environment and preferences. It makes it possible to change selected initialization settings in usys.ini without restarting the application. For more information, see [Setup Utility](SetupUtility.md "The Setup utility enables you configure a Uniface application to your local environment and preferences. It makes it possible to change selected initialization settings in usys.ini without restarting the application.").

## Applies To

  * [Startup Shells for Client/Server Applications](apsForApplications.md "An application startup shell is the first object that is executed when a Windows or character mode application is started. It determines how the application is initialized and the first form component that is displayed.") (Windows only)