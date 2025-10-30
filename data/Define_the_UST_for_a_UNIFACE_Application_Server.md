[📋 Table of Contents](../toc.md)

---

# Define Uniface Server Types (USTs)

Each UST identifies a specific Uniface Server configuration. It can be defined in the assignment file of the Uniface Router, or it can be provided to the Uniface Router by a Uniface Server that has been started manually.

  1. Create an assignment file for each Uniface Server to contain default paths for locating databases, files, and components.

For example, for a Uniface Server that has the UST (Uniface Server name) Sales, you could create sales.asn:
         
         ;sales.asn
         [PATHS]
         $DATA = MSS:DB:MAIN|user|pass
         
         [ENTITIES]
         *.* = $DATA:*.*

  2. Define the UST in the SERVERS] section of the Uniface Router's assignment file.

For example:
         
         [SERVERS]
         Sales= userver.exe /asn=sales.asn /maxidle=120 
         HR=userver.exe  /asn=hr.asn

  3. If you start a Uniface Server manually (instead of having the Uniface Router do it), specify the UST on the command line using the /ust switch. 

For example: 
         
         userver.exe /asn=sales.asn /dnp=TCP:ahost+13002 /ust=Sales /maxidle=120