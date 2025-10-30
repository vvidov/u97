[📋 Table of Contents](../toc.md)

---

# Transaction Control on Rdb

## Connections

It is possible to have multiple connections to Rdb from one process. 

As the default, each time Uniface opens a path to Rdb and if there is no existing connection, the connector starts a new connection. If no connection name is specified, the connector generates one automatically. This serves to identify the connection. The advantage of multiple connections is that each connection is independent, and each contains its own transaction controls. 

Connections can be shared, however, if the path assignments in the assignment file are set up to do this. For example, you can set up two paths with the same connection name, or specify one path to a number of databases. When a connection is shared, all actions on the paths that share the connection are contained in the same transaction. 

## Transaction State

The U4.1 connector can access the database in the following ways: 

  * Via a single channel, where the connector switches between a READ WRITE and READ ONLY transaction 

  * Via dual channels, where one channel is dedicated to READ ONLY transactions and another dedicated to READ WRITE transactions. 

The connector ensures that any actions on a connection are always performed within a well-defined transaction. If there is no transaction and an action has to be performed, the connector will start a transaction. The type of transaction used depends on the settings of the connector options for USYS$RDB_PARAMS in the assignment file. 

## Single Channel

With the single channel option set, the connector starts a READ ONLY transaction (unless the READ WRITE option has been specified) by default. If a write action has to be performed on the connection and the current transaction is a READ ONLY, the connector commits the READ ONLY transaction (closing all cursors) and starts a READ WRITE transaction. This READ WRITE transaction is maintained until a commit, rollback, open, or close Proc statement is issued. 

When the connector commits the READ ONLY transaction before it starts the READ WRITE, all open cursors are closed. This can prevent Uniface from completing an unfinished hitlist. To avoid this possible problem, specify the READ WRITE option, in which case the connector will use READ WRITE transactions exclusively. This will, however, decrease concurrency. 

## Dual Channels

The alternative to the single channel option is the [dual channels](dual_channels.md "Use dual channels per connection.") option. With this option set, the connector creates two channels for each connection. On the first channel the connector will start a READ ONLY transaction for reading data, and on the second channel, a READ WRITE transaction for write actions. For read actions, the READ ONLY channel is used. The connector switches to the READ WRITE channel when a write action is required. The Proc statements commit, rollback, open and close always apply to both the READ ONLY and the READ WRITE channel. 

When the dual channels option is used to prevent the completion of the hitlist, you should postpone the commit and rollback Proc statements until the completion of the hitlist. 

**Related Information**  

[Database Access on Rdb](RdB_LOGON_PATH.md)