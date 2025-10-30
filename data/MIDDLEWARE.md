[📋 Table of Contents](../toc.md)

---

# MIDDLEWARE

Specifies the middleware module to use and the path to a Uniface Server host. 

Module:Host|{Domain\}User|Password|UST

## Arguments

  * UV8:Uniface TCP/IP middleware module

  * Hostmachine where the Uniface Server is installed; can be specified as a host name or as an IP address 

  * DomainWindows only, an optional domain name on the host machine

  * Useruser name to start the Uniface Server process

  * Passwordpassword required to start the Uniface Server process

  * USTUST of the Uniface Server you want to start; default for Uniface Web Application Server is wasv

## Description

The MIDDLEWARE parameter must be set for each Uniface servlet; there is no default.

    UV8:113.105.399.22|webuser|webpass|wasv

**Related Information**  

web.xml

Web Request Dispatcher (WRD)

SOAP Request Dispatcher (SRD)