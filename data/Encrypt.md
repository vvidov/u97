[📋 Table of Contents](../toc.md)

---

# Encrypt

Used to encrypt data in a field when writing to the database, so the developer can implement secure systems. 

Characteristic | Description  
---|---  
Trigger abbreviation| ENCR  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Encrypt trigger is activated when data for the field is written to the database. 

When writing data to the database, the write statement in the Write (or Write Up) trigger for the entity activates the Encrypt trigger for each field in the entity for which the Encrypt trigger contains Proc code. 

The Decrypt trigger for the field is also activated by the write statement immediately after firing the Encrypt trigger, providing the trigger contains Proc code. This is to synchronize internal data representation. 

## Description

The Encrypt and Decrypt triggers enable you to implement secure systems. These triggers must provide _round trip_ (inverse) results; that is, the source data in the database at the start of the process should be the same as the result after decryption and encryption. 

You can also use this trigger to convert an unsupported DBMS data type into one that Uniface can handle. 

Encryption can be done in either Proc or 3GL. 

## Proc-Based Encryption

In Proc, you can use $encode to encrypt data and $decode to decrypt data.

If you decide to use Proc, a low-maintenance solution that allows easy local overrides is to call a local Proc module. You can code the call statement for the field in the application model, and place the local Proc module (entry...end block) in any of the Local Proc Modules triggers: component level, entity level, or field level. 

## 3GL-Based Encryption

For 3GL-based encryption, you can write a 3GL service for decryption and encryption and use the activate statement to activate it. 

**Related Information**  

[Decrypt](Decrypt.md "Used to decrypt data for a field when reading from the database, so that the developer can implement secure systems.")

Local Proc Modules, component level

Local Proc Modules, entity level

Local Proc Modules, field level

Store

Write

Write Up

Call-Out From Encrypt and Decrypt Triggers