[📋 Table of Contents](../toc.md)

---

# Accessing Rdb from 3GL 

You can establish a connection to Rdb with the U4.1 connector and the service functions provided by the RDB connector for use by 3GL routines. 

The U4.1 connector for DEC Rdb is compiled with an SQL-option that allows multiple connections to DEC Rdb. The method enables the U4.17.0 connector for DEC Rdb to work on one connection (the default connection) and the 3GL to work on another connection. 

To maintain the 3GL and default connections you need to establish the connection and return control to Uniface.

![Note icon](../images/note_icon.gif)Note:  When establishing two or more connections it is the responsibility of the 3GL program to prohibit concurrency problems. Deadlock may occur even though the two connections belong to one process. 

To maintain the 3GL and default connections:

  1. Start a connection for the 3GL (separately from the default connection). 

  2. Perform your actions on this connection. 

  3. If further processing is required via the 3GL connection, switch to the default connection.

When control is given to the user, the 3GL and default connections exist. You must switch between the default connection and the 3GL connection as required. 

  4. Disconnect from your 3GL connection. 

The following is an example of user-defined 3GL implemented using dynamic SQL. The example EXAM_DYN_SQL.SC shows how to make a connection and how to switch between connections using dynamic SQL. 

Perform the following compile command: 

    presql /cc /sqloptions=(connect) exam_emb_sql.sc

Assign the presql variable to: 

    sql-precompiler ( presql :== $sql$pre )

For the compilation to succeed there must be a database called TEST with a table named TESTENTITY, created using the following SQL: 

    create table testentity (pkfield bigint, indexfield bigint, datafield
    char(30),primary key ( pkfield ) deferrable );

This program contains three procedures: 

  * OPENCONNECTION

This procedure: 

    1. Opens a connection to Rdb; the name of the connection is THREEGLCON. 

    2. The database TEST is attached to this connection, using the database handle (alias) THREEGLHANDLE. 

    3. Switches back to the default connection so that the connector can continue. 

Perform this procedure once, (for example, from the APPLICATION EXECUTE trigger). 

  * THREEGLACTION

This procedure: 

    1. Switches from the default connection to the 3GL connection. 

    2. Performs the 3GL-defined procedures. 

    3. Switches back to the default connection from the 3GL connection. 

  * CLOSECONNECTION

This procedure: 

    1. Closes the 3GL connection. 

    2. Switches back to the default connection. 

Perform this procedure once, when no more 3GL has to be performed.