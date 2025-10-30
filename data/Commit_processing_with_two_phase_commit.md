[📋 Table of Contents](../toc.md)

---

# Commit Processing With Two-Phase Commit 

When one of the DBMSs supports two-phase commit, the commit process is different. Uniface issues commit and rollback statements for multiple DBMSs so that the risk of incomplete transactions getting committed is minimized. 

Uniface first issues a _prepare to commit_ signal to all the DBMSs which support two-phase commit. If this operation succeeds, Uniface sends a commit to the DBMSs which do not support two-phase commit. The DBMSs from the first round then receive the final commit signal. This process is shown in the example in the figure: 

Figure 1. Commit Processing With Two-Phase Commit  
![Commit Processing With Two-Phase Commit](../images/commit_with_twophase.jpg)

## Rollback on Error

If an error occurs at any point in the process, Uniface will only issue a rollback if it is coded to do so in the 4GL code, and only to the DBMSs which have not yet been committed. The possible areas of risk are when one DBMS has received the final commit, and the network fails before the next one can receive its final commit signal. If the network fails at either of these points, an incomplete transaction is committed. 

## Minimized Risks With Two-Phase Commits

Every step is taken, however, to make this window of vulnerability small. Uniface first checks the logical integrity of a transaction before doing any modifications. It then checks whether all network connections are functioning before starting to commit. The highest risk is limited to the time between successive connector requests. This is generally a slight fraction of a second. 

**Related Information**  

$TWO_PHASE_COMMIT