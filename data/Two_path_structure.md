[📋 Table of Contents](../toc.md)

---

# Two-Path Structure

For each connector that you include in your Uniface installation, the installation procedure creates a two-path structure leading to that connector. The default path is directed to the installation path and the installation path is directed to the connector itself. 

For example, if you include a connector for Sybase in your installation, you automatically have: 

  * The default path $SYB 

  * The installation path $INS_SYB 

  * The connector itself, SYB 

  * An assignment that directs the default path, $SYB, onto the installation path, $INS_SYB 

  * An assignment that directs the installation path, $INS_SYB, to the connector, SYB 

This structure is used for each DBMS, network, and GUI connector that you include in your installation. Each connector is identified using the three-letter connector code. For example, if you include the network connector for TCP/IP, the default assignment file automatically includes the default path $TCP, the installation path $INS_TCP, and the connector TCP. 

Uniface creates this two-path structure so that you can channel a number of paths, such as $SYB, $DEF, $IDF, and so on, into a single path such as $INS_SYB. 

This two-path structure: 

  * Minimizes the number of paths to the DBMS that are open at any one time. This can be important for a DBMS that has a limited number of open channels or logons available. 

  * Allows you to switch several paths to another DBMS or network with only one assignment, for example, by changing $DEF from $INS_CIS to $INS_SYB or by changing $SYB from $INS_SYB to $INS_CIS. 

Although this two-path structure is present after installation, it is possible that it is not necessary in your situation. In any case, you can use your own assignments to define your environment.