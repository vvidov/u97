[📋 Table of Contents](../toc.md)

---

# Decrypt

Used to decrypt data for a field when reading from the database, so that the developer can implement secure systems. 

Characteristic | Description  
---|---  
Trigger abbreviation| DECR  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Decrypt trigger is activated whenever data for the field is fetched from the database. When optimistic or cautious locking is in effect, this trigger is activated when the data is initially fetched and again when it is fetched and locked. 

Uniface activates the Decrypt trigger (if it contains Proc code) for each field of an occurrence, when that occurrence is fetched into the component as a result of the read statement in the Read trigger for the entity. 

The Decrypt trigger is also activated by the write statement, immediately after the Encrypt trigger (if the trigger contains Proc code) to synchronize internal data representation. 

## Description

The Encrypt and Decrypt triggers enable you to implement secure systems. These triggers must provide _round trip_ (inverse) results; that is, the source data in the database at the start of the process should be the same as the result after decryption and encryption. 

You can also use the Decrypt trigger to convert an unsupported DBMS data type into one that Uniface can handle. For other kinds of format conversions, consider the Format and Deformat triggers. 

Decryption can be done in either Proc code or 3GL. In Proc, you can use $encode to encrypt data and $decode to decrypt data. For 3GL-based encryption, you can write a 3GL service for decryption and encryption and use the activate statement to activate it. 

**Related Information**  

Encrypt

Format

Deformat

Call-Out From Encrypt and Decrypt Triggers