[📋 Table of Contents](../toc.md)

---

# O

Restrict to Open/SQL. 

USYS$INS_PARAMS O

## Description

Setting this connector option changes the way in which the connector interacts with Ingres. 

Setting this connector option, does the following: 

  * Disables support for stored procedures. 

  * Disables support for two-phase commit. 

  * Packing codes which are normally mapped to the Money storage format are mapped to the Float storage format. 

  * Ingres naming conventions are enforced. For information about Ingres naming conventions, see your Ingres documentation.