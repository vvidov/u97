[📋 Table of Contents](../toc.md)

---

# Environment Considerations for Rdb

## Network Considerations

Use Uniface for transparent network connectivity. Alternatively, use the Rdb network capabilities. 

For example, when using the two nodes, VMS1 and VMS2 you can use the following assignments to address database db1 on your local machine, database db2 on node VMS1, and database db3 on node VMS2: 

    $RDB1 RDB:dka300:[databases]db1||
    $RDB2 RDB:VMS1::dkb0:[development]db2||
    $RDB3 RDB:VMS2::dka0:[dba]db3||

See your Rdb documentation for more information.