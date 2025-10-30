[📋 Table of Contents](../toc.md)

---

# Transaction Control 

A transaction is a complete, logical unit of work. It usually involves adding, deleting or updating one or more logically related records in one or more databases. With Uniface, you can explicitly define a transaction with the commit Proc instruction. If an error occurs, a transaction can be rolled back with the rollback Proc instruction.

A Uniface transaction is the processing which occurs between two commit Proc instructions, or between the start of an application and the first commit. If an error occurs, the rollback statement can undo changes made in the database. The database remains as if the transaction had never taken place. 

## DBMS Behavior

Not all DBMSs support commit and rollback. For DBMSs that do not completely support this function, commit and rollback unlock only occurrences in the database; the two instructions are thus identical. Be particularly careful with locks when using record-level systems such as RMS, because the write action releases the lock as well, which means that you can unlock an occurrence before the commit has taken place. For more information, see [Locking Strategies](Locking_strategies.md "Locking means protecting one or more rows from being overwritten by other users while you are working with those rows. Working with rows can be defined as either the simple act of reading those rows from the database, or the act of modifying those rows after retrieving them and before storing, or the act of storing those modified rows. The state that initiates locking depends on the type of locking which has been applied or defined.").

## Defining a Transaction

When using the commit and rollback Proc instructions, first decide what constitutes a logical unit of work. For many applications, a transaction begins when a component starts, and ends when the user tries to ^STORE. In this case, a commit instruction is usually issued after a successful store. 

The following Proc code defines this operation. Error conditions are indicated by negative values returned to $status. The Proc checks $status and either commits the transaction or rolls the transaction back, displaying the error in the message frame. 

     store
    if ($status < 0)
    message "Error # %%$status <STORE> not done."
    rollback
    else
    message "Transaction successfully completed."
    commit
    if ($status < 0)
    message "Commit error, rollback performed."
    rollback
    endif
    endif

## Locking

Occurrences in the database that are updated by a transaction remain locked until a commit or rollback instruction is issued. The commit Proc instruction unlocks all occurrences. For this reason, the transaction should usually be as short as possible in order to allow other users access to data. The rollback Proc instruction also unlocks all occurrences. 

## Automatic Rollback at Application End

When an application ends, Uniface automatically issues a rollback, to take into account any errors which may cause the application to end. Therefore, you should ensure that all transactions have been completed, that is, that a commit instruction is issued before the normal completion of an application. 

An easy way to ensure this is to place a commit instruction after the run instruction in the Application Execute trigger in the startup shell.

**Subtopics**

  * Two-Phase Commit  
Physical referential integrity across more than one database (that is, distributed databases) requires a two-phase commit. This is because there is one separate commits per database (although Uniface can issue one commit to commit a path which leads to several databases). A two-phase commit allows the DBMS to ensure that modifications written to several physical locations can all be written correctly before issuing the final commit. 
  * [Commit Processing Without Two-phase Commit](Commit_processing_without_two_phase_commit.md)  
Uniface maintains an internal list of the DBMSs currently open. When executing a commit instruction, Uniface goes to each DBMS one by one, issuing a commit instruction. 
  * [Commit Processing With Two-Phase Commit](Commit_processing_with_two_phase_commit.md)  
When one of the DBMSs supports two-phase commit, the commit process is different. Uniface issues commit and rollback statements for multiple DBMSs so that the risk of incomplete transactions getting committed is minimized. 

**Related Information**  

[commit](commit.md "Commit a transaction to a DBMS or path.")

[rollback](rollback.md "Undo the transaction \(if supported by DBMS\).")