[📋 Table of Contents](../toc.md)

---

# CONNECT

Connect to the Uniface Router.

operation CONNECT  
params  
   string HostID  : IN ; (C80)  
   string Connet  : IN ; (C3)  
   string Conaddr : IN ; (C8)  
endparams

## Parameters

  * Hostmachine on which the Uniface Router is running; the default is localhost.

The Router Monitor must connect to the Uniface Router using TCP4. It has not yet been upgraded to use TCP6 connections, although it will display both TCP4 and TCP6 connections.

  * Connetnetwork protocol to connect to the Uniface Router; the default is TCP

  * Conaddraddress on the host to connect to (for example, the port); the default is 13001

## Return Values

If successful, $status is set to 0. Otherwise, see [Table 1. Uniface Router Monitor Operation Return Codes](UROUTMON_875FBCE5525ACB3014071A297A762B4D.html#concept_875FBCE5525ACB3014071A297A762B4D__table_7312F41A29EF37D0365C2D70280D8DC1).

## Use

Allowed in all Uniface component types. 

## Description

The CONNECT operation connects to the Uniface Router.