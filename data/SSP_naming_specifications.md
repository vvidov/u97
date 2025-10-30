[📋 Table of Contents](../toc.md)

---

# Naming Specifications for Service Store Procedures

For Service Stored Procedures, the signature of the Stored Procedure Component maps the names of Uniface components, operations, and parameters to the name of a package, procedure, and parameter names in the procedure. 

Names of Uniface components, operations, and parameters are always in uppercase, but the names of stored procedures may be lowercase and case-sensitive. Furthermore, you may want to qualify the name of a stored procedure, for example, by specifying the schema or package in which the procedure is defined. 

In the Signature Editor, you can define a literal name for each component, operation, and/or parameter, thereby mapping the Uniface names to the procedure names. The actual names Uniface uses to activate service stored procedures depends on this mapping.

The following tables describe the effect that the literal name has on the actual name used. 

## Component Names

A component name can be used to qualify operation names. For some databases, the component name can refer to a package. For others, it refers to a schema.

Table 1. Component Name Specification Literal Component Name |  Component Name Used |  Example  
---|---|---  
|  UnifaceComponentName1 |  DBSSP  
Specified |  LiteralComponentName2 |  sp  
  
## Operation Names

The component operation name is mapped to a stored procedure name, so the operation name must resemble the stored procedure name. 

Table 2. Operation Name Specification Literal Operation Name |  Operation Name Used |  Example  
---|---|---  
|  UnifaceOperationName1 |  SP1  
Specified |  LiteralOperationName2 |  sp1  
  
## Parameter Names

The number and order of the operation parameters must match those within the stored procedure. 

The operation parameter name is mapped to a formal parameter name within the stored procedure, so all operation parameter names must resemble the stored procedure parameter names. 

Table 3. Parameter name specification Literal Parameter Name  |  Parameter Name Used |  Example  
---|---|---  
|  UnifaceParameterName1 |  PARAM1  
Specified  |  LiteralParameterName2 |  Param1  

____________________

1|  The default name used by Uniface; always uppercase  
---|---  
2|  The package or schema name; case-sensitive  
---|---