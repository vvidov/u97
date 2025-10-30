[📋 Table of Contents](../toc.md)

---

# Transaction Auto Commit

Indicates whether transactions with this component are automatically commited if the instance that started the transaction is deleted.

Attribute | Value  
---|---  
Physical Property Name| COMMIT  
Property Type| boolean  
  
## Description

This property specifies how a transaction is ended if the component instance that started the transaction is deleted. The default action is rollback. However, if this property is selected, a commit is performed.