[📋 Table of Contents](../toc.md)

---

# Set the Sybase Packet Size

  1. n the application assignment file, set the tds_packetsize option. For example:
         
         USYS$SYB_PARAMS tds_packetsize 1024

  2. Use sp_configure to change the following settings: 

     * maximum network packet sizemust be set to a value which is a multiple of 512.

     * additional netmemmust be at least three times the maximum network packet size.

For example:
    
    sp_configure "maximum network packet size", 2048
    sp_configure "additional netmem", 6144

  3. Run the RECONFIGURE program to commit the new settings.

  4. Restart the SQL server.

**Related Information**  

tds_packetsize