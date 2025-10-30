[📋 Table of Contents](../toc.md)

---

# no defer

Do not defer the evaluation of constraints, evaluate at verb time (default). 

USYS$RDB_PARAMS = no defer 

USYS$RDB_PARAMS = V

## Use

The no defer (V) and defer (E) connector options are mutually exclusive. 

## Description

Rdb can evaluate constraints at two points in time. The first is when the SQL statement is executed and the database is updated. This is known as checking the database at verb time and is the default behavior (selectable with the V connector option). 

The second possibility is to defer these checks until the transaction is committed. The advantage here is that you can run transactions that violate the referential integrity rules during the transaction, but comply with the rules by the time the transactions are complete (selectable with the E connector option). 

If you defer the referential integrity constraints checks, you must check the status (in $status) of the transaction when you commit. The following example shows a typical Proc module to do this: 

    ;TRIGGER: Store
    store
    if ($status < 0)
      message "Store failed."
    else
      commit
      if ($status < 0)
        message "Store failed."
        rollback
        if ($status < 0)
          message "Rollback failed."
        endif
      else
        message "Store succeeded"
      endif
    endif

To use the defer connector option, the constraints you want to defer must have been created as deferrable constraints. 

**Related Information**  

[defer](defer.md "Defer the evaluation of constraints \(evaluate at commit time\).")