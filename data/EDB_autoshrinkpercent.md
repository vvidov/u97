[📋 Table of Contents](../toc.md)

---

# autoshrinkpercent

Amount of free space to allow before automatically shrinking the database.

USYS$EDB_PARAMS autoshrinkpercent = Percentage

## Arguments

Percentagepercentage of the database that is free space. The value must be an integer from 0 to 100; default is 60.

## Description

For example, if Percentage is set to 70, EDB shrinks the database when the free space exceeds 70% of the database size. A value of 0 disables automatic shrinking.