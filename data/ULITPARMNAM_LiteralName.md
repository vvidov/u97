[📋 Table of Contents](../toc.md)

---

# Literal Name

Literal name of the parameter

Attribute | Value  
---|---  
Physical Property Name| ULITPARMNAM  
Property Type| single-line string  
  
## Description

For non-Uniface implementations, specify a case-sensitive name for the parameter. Uniface maps the parameter name to the literal name. 

The parameter name can be a maximum of 32 characters. All NLS characters are valid, but the first character must be a letter. 

For C implementations only, if you create a new parameter in the Define Signature form, Uniface generates the default name ComponentName_ParameterName to ensure that it is unique. 

**Related Information**  

[Parameters](Parameters.md "Parameters are values that are passed into or out of an operation.")

[Component Implementations](Component_implementations.md "A component implementation defines the technology used to deploy it. Each component can have one or more implementations, making it possible for users to choose the implementation they want to use when the application is deployed. The component signature defines the implementations a component has.")