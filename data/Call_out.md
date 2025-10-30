[📋 Table of Contents](../toc.md)

---

# Call-Out

Uniface components can activate non-Uniface components, a process known as _call-out_. 

Uniface components can call out to non-Uniface components with activate and newinstance Proc statements. 

The middleware driver is able to translate and route these statements to the non-Uniface environment. In this way, instances of non-Uniface components can be created, operations can be invoked, data can be passed, and, if necessary, the non-Uniface component instances can be deleted. 

Mapping information that might be required can be defined in the Signature Editor. Uniface uses signatures to identify components and their interfaces. This information is made available at run time in the Uniface Runtime Repository. 

An example of call-out is a Uniface component that communicates with MQ-Series via a C API. 

**Related Information**  

[Call-In](Call_in.md "Non-Uniface environments can call in to Uniface components. All communication is passed to the Uniface components, making it possible to create and delete instances of the Uniface components, invoke their operations, and pass data to and from the components")

Signatures

Signature Editor