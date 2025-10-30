[📋 Table of Contents](../toc.md)

---

# I Info

Information (connector characteristics). 

## Modes

  * Mode 0provides Uniface with DBMS and connector characteristics. The mode 0 Info request must be successful. The Info request can be called several times, although identical characteristics should be returned for each call. 

  * Mode 1provides Uniface with the user name and password corresponding to the current logon path. If the connector is not capable of providing logon information, this can be unsuccessful. This request is called when there is a reference to $user or $password in Proc language. 

## Conditions

When the Info request is called in mode 1, there is a current logon path. 

## Description

This request provides Uniface with DBMS and connector characteristics, or supplies logon information. 

**Related Information**  

Uniface I/O Behavior