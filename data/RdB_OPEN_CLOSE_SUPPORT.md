[📋 Table of Contents](../toc.md)

---

# Open/Close Support on Rdb

Both open and close statements are supported. 

For each attached database Rdb requires an alias. Using that alias, Rdb knows which database contains a certain table or index. This way, multiple databases can have tables and indexes with the same names and still be part of a single transaction. 

When logging on to a database from within Uniface, the connector generates the alias. You can also specify the alias in the assignment file. For example: 

    $RDB RDB:hongkong#hong||

This causes the connector to generate the alias hong for access to the hongkong database. If you specify the same alias more than once for a database, the connector adds a unique consecutive number to that alias each time it is specified. The connector uses 2 for the second alias, 3 for the third alias, and so on. For example: 

    $RDB RDB:hongkong#hong||
    $RDB2 RDB:hongkong#hong||
    $RDB3 RDB:hongkong#hong||

In this case, the first path $RDB uses the alias hong to access the hongkong database. The second path $RDB2 uses the alias hong2 to access the same database, and the third path $RDB3 uses the alias hong3. 

To avoid this consecutive numbering, you can use a different alias for each path you define. For example: 

    $RDB RDB:hongkong#hong||
    $RDB2 RDB:hongkong#kong||
    $RDB3 RDB:hongkong#amsterdam||

If you omit the alias and the hash sign (#), the connector uses the database name as the alias. Subsequent paths defined this way use the database name followed by a unique, consecutive number as the alias. The connector uses2 for the second path, 3 for the third path, and so on. 

If you do not specify an alias but do include the hash, the connector uses the default alias. This can only be used once. If a subsequent assignment also uses the default alias, Uniface generates an error when you attempt to open that path. 

If you open a database using an assignment that does not contain a connection name, the connector starts a connection with a generated unique name. If the assignment contains a connection name but there is no connection present with that name, the connector creates a new connection. When there is a connection with the name specified in the assignment, the connector attaches the specified database to that existing connection. 

You can have a maximum of 256 paths open at any one time and a maximum of 256 connections to Rdb at any one time. 

![Note icon](../images/note_icon.gif)Note:  You can only attach databases to a connection when not in a transaction. It is recommended that you open paths that attach databases to an existing connection in the EXECUTE trigger of the form. You can always open paths that will start a new connection. It is not recommended to use entity assignments to map entities from the $IDF path to different Rdb databases. 

The following example illustrates how to open paths to different databases from within Uniface. The assignment file specifies three different paths, each to a different database, using one connection fast: 

    $RDB1 RDB:hongkong@fast#hong||
    $RDB2 RDB:amsterdam@fast#adam||
    $RDB3 RDB:london@fast#lond||

It is recommended that you open paths in the EXECUTE trigger of a form with the following Proc coding: 

    ;TRIGGER: EXECUTE
    commit
    if ($status < 0)
       message "Commit failed."
    endif
    
    open "||","rdb1"
    if ($status < 0)
      message "Failed to open $rdb1 path to Rdb. Contact system administrator."
      return(-1)
    endif
    
    open "||","rdb2"
    if ($status < 0)
       message "Failed to open $rdb2 path to Rdb. Contact system administrator."
       return(-1)
    endif
    
    open "||","rdb3"
    if ($status < 0)
       message "Failed to open $rdb3 path to Rdb. Contact system administrator."
       return(-1)
    endif

The close statement closes the path concerned. If there is only one path on the connection associated to this path, the connection is closed as well. 

## Login Information

You must supply a database name. Password and user ID are not required. The database name can be a complete OpenVMS file specification, and may include device, account, and node name. Provide this name using the standard OpenVMS syntax. 

If you need the current alias name for your connection, you can obtain it using the fake SQL command: 

    sql "?aliasname", "rdb"

[$result](result.md "Return the result of certain Proc statements and tree widget events.") will contain the alias name (if an alias was specified in the logon string) or the database name (if no alias was specified in the logon string).