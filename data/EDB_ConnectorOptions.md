[📋 Table of Contents](../toc.md)

---

# EDB Connector Options

You can assign connector options by setting USYS$EDB_PARAMS in the [DRIVER_SETTINGS] section of the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 

USYS$EDB_PARAMS Option {, Optionn} 

## Options

  * [create db](create_db.md "If the database file does not yet exist, creates a database file in the path specified by the connector setting.")

  * isolation

You can set the following options on each EDB volume when the volume is first mounted:

  * [autoshrinkpercent](EDB_autoshrinkpercent.md "Amount of free space to allow before automatically shrinking the database.")

  * [bufferpoolsize](EDB_bufferpoolsize.md "Specifies the size, in bytes, of the buffer pool used to cache pages and to manage transactions.")

  * defaulttimeout

  * flushinterval

  * maxnotifychanges

Except for the create option, it is unlikely that you will need to specify the other options.