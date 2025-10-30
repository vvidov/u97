[📋 Table of Contents](../toc.md)

---

# $occcrc

Set or return the CRC checksum of an occurrence. 

$occcrc(EntityName)

$occcrc(EntityName) = CheckSum

## Parameters

  * EntityNameentity name 

  * CheckSumeight-character hexadecimal string 

## Return Values

  * Eight-character hexadecimal string that represents the current values of an occurrence's fields. It is the CRC checksum as calculated by the database driver for database occurrences. 

  * An empty string for non-database occurrences 

If $occcrc is not equal to an eight-character hexadecimal string, $procerror is set to the error constant <UPROCERR_RANGE>. 

## Use

Allowed in all Uniface component types.

## Description

$occcrc returns an eight-character hexadecimal string that represents the current values of an occurrence's fields. If the occurrence's field values change, the CRC checksum calculation yields a different result. 

$occcrc can be set by $occcrc, and by Proc statements that load data from a disconnected record set: xmload, webload, and structToComponent. These commands set the CRC to match the value in the disconnected record set. Otherwise, $occcrc is set automatically when loading data from a database. 

![Note icon](../images/note_icon.gif)Note: The CRC is not set if the entity's Locking property is set to No Updates.

## Disconnected Record Sets

CRC checksum values are required for disconnected record sets, and are produced automatically by Uniface when loading data from a database, or when creating or loading data from XML, JSON, or Structs. They are used by reconnect to determine if an occurrence can be updated by a disconnected occurrence. reconnect does not update an occurrence unless the CRC value in the data stream matches the value of $occcrc for the occurrence in the component. 

## Disabling CRC Checks During reconnect

If you set the value of $occcrc for an occurrence to 00000000, the reconnect command does not carry out a CRC check before merging data from the disconnected occurrence.

**Related Information**  

Disconnected Record Sets

Proc for Disconnected Record Sets

Occurrence Metadata

Reconnect Process