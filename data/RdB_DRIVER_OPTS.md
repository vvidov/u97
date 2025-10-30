[📋 Table of Contents](../toc.md)

---

# Rdb Connector Options

You can assign connector options by setting USYS$RDB_PARAMS in the [DRIVER_SETTINGS] section of the assignment file.

USYS$RDB_PARAMS Option {, Optionn}

## Options

  * [cache size](cache_size.md "Specify the allowed number of cached statements.")

  * [case sensitive](case_sensitive.md "Search case-sensitive \(default\).")

  * [defer](defer.md "Defer the evaluation of constraints \(evaluate at commit time\).")

  * [delay](delay.md "Wait seconds for lock to succeed.")

  * [disable referential integrity](disable_referential_integrity.md "Disable referential integrity checks in RDB.")

  * [dual channels](dual_channels.md "Use dual channels per connection.")

  * [enable referential integrity](enable_referential_integrity.md "Check for referential integrity violations.")

  * [fast first](fast_first.md "Fast first query optimization.")

  * [ignore case](ignore_case.md "Search ignoring case.")

  * [lock cautious](lock_cautious.md "Use cautious locking.")

  * [lock optimistic](lock_optimistic.md "Use optimistic locking \(default\).")

  * [no defer](no_defer.md "Do not defer the evaluation of constraints, evaluate at verb time \(default\).")

  * [no wait](no_wait.md "Do not wait for lock to succeed \(default\).")

  * [open cursors](open_cursors.md "Specify the allowed number of open cursors.")

  * read committed

  * read write

  * repeatable read

  * serializable

  * single channel

  * stored proc halt

  * stored proc nohalt

  * total time

  * upgrade integrity

  * upgrade modules

  * wait

  * scope transaction

**Related Information**  

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")