[📋 Table of Contents](../toc.md)

---

# Commit Processing Without Two-phase Commit 

Uniface maintains an internal list of the DBMSs currently open. When executing a commit instruction, Uniface goes to each DBMS one by one, issuing a commit instruction. 

The DBMSs are committed in the same order they were opened. In the following illustration, the DBMS on $path1 is committed before the database on $path3.

Figure 1. Commit Processing Without Two-Phase Commit  
![The DBMSs are committed in the same order they were opened.](../images/commit_without_twophase.jpg)

**Related Information**  

Two-Phase Commit