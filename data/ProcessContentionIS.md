[📋 Table of Contents](../toc.md)

---

# Performance Contention

Concurrent processes might simultaneously allocate the same resources, such as certain parts of internal memory or specific rows of a table. Intensive use of the same resources by various processes cause contention and can decrease performance. In such situations, it is worthwhile to rearrange the application architecture so the required resources are allocated more selectively. An obvious way to do this is to reconsider the transaction definitions by minimizing the locking periods, the amount of locked data, or both.

The following suggestions can also help reduce process contention:

  * Attach componentsuse the /attach switch when you create instances of Uniface forms, services, and reports. This ensures that all the attached child instances of the component are removed before the current instance exits, thereby freeing system resources.

  * Avoid using the read/lock Proc instructionthe read/lock instruction results in paranoid locking. It is recommended that you avoid using this instruction for online transactions, because so many locks are required.

  * Minimize the size of transactions.

**Subtopics**

  * Transactions  
Transactions play a particular role for stateful components, because these components usually remain active for long periods of time while passing through various states. In principle, each state requires that resources be allocated to it.
  * [Locking](Locking.md)  
Uniface offers three locking strategies and various Proc instructions for implementing transactions.
  * Benefits and Risks of U_VERSION  
U_VERSION is a special field that Uniface uses during update or delete operations to ascertain whether a row of data has been changed by another process. If the value of U_VERSION has not changed, Uniface assumes that nothing else in the row has changed. Without U_VERSION, Uniface checks the value of every field in the row for changes. 
  * [Asynchronous Services and Reports](AsynchronousComponents.md)  
Uniface enables services and reports to run in parallel. By default, services and reports run in synchronous communication mode. Each time the component activates an operation, it waits until the operation completes before proceeding. 
  * [Modal Versus Non-Modal Forms](ModalVsNonModalForms.md)  
Non-modal forms cause an extra system load compared to modal forms. The non-modal forms generally run in parallel to support the same end-user task, so the allocation of the same resources also changes, resulting in contention.
  * [Parallel Processing of the Same Transaction](ParallelProcessing.md)  
Concurrent transactions carry a serious risk for contention. This is especially so when running the same transaction concurrently, because the same resources are allocated repeatedly.