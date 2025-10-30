[📋 Table of Contents](../toc.md)

---

# Checksum (CRC)

Add or remove the crc attribute from the selected entity node in the DTD tree. 

CRC checksum values are required for disconnected record sets, and are produced automatically by Uniface when loading data from a database, or when creating or loading data from XML, JSON, and Structs. They are used by the reconnect process to determine if an occurrence can be updated by an XML stream. 

The occurrence CRC checksum can be set or inspected using [$occcrc](occcrc.md "Set or return the CRC checksum of an occurrence.").