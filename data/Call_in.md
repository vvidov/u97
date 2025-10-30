[📋 Table of Contents](../toc.md)

---

# Call-In

Non-Uniface environments can call in to Uniface components. All communication is passed to the Uniface components, making it possible to create and delete instances of the Uniface components, invoke their operations, and pass data to and from the components 

To be able to translate the communication between the different environments, the URB uses call-in mapping information that can be defined in the Signature Editor. This information is compiled into the Uniface Runtime Repository. 

The non-Uniface environment is responsible for instantiating the Uniface component.

Examples of call-in include: 

  * A Uniface service that is called from a Visual Basic component using COM. 

  * A Uniface service that is called from a Web services client using SOAP.

**Related Information**  

Call-Out

Signatures

Signature Editor