[📋 Table of Contents](../toc.md)

---

# Mapping Java Methods to Uniface Operations

To a Java program, Uniface is a class factory, capable of creating instances for new components. To do this, use the Java new operator and the Java class UnifaceComponent. For each Uniface component signature, a class is derived from UnifaceComponent and the component operations are mapped to the Java class methods. 

The following is a simple example: 

The Proc statement newinstance is called from the Java code by the following constructor: 

    public Average (Properties instProps)

where the instProps is a list of component instance properties. 

The new class, Average, is a class derived from UnifaceComponent. 

The Average class is generated from a Uniface signature called AVERAGE. The operations coded in the service are mapped to the following methods: 

  * Uniface operation ACCEPT, which is a generated operation, maps to the following Java method: 
        
        public int ACCEPT()

  * Uniface operation CALCULATE, which is a user-defined operation, maps to the following Java method: 
        
        public double CALCULATE (double num1, double num2)

  * Uniface operation EXEC, which is a generated operation, maps to the Java following method: 
        
        public int EXEC ()

  * Uniface operation REMOVE, which is a generated operation, maps from Java to the deleteinstance statement in Uniface. 

The parameters for the CALCULATE method are supplied in the following piece of Uniface-generated Java code: 

    Object params[] = new Object[4];
    params[1] = new Double(num1);
    params[2] = new Double(num2);

which supplies the IN/INOUT parameters. The following activate statement then activates the Uniface operation CALCULATE and passes to it the parameters: 

    activate ("calculate", params);

The illustration shows how Java operations use the activate method as their entrance to Uniface operations: 

Figure 1. Activate as a gateway to Uniface services  
![Graphical content.](../images/actgateuniser.jpg)

The methods specified in the Java program are wrapped in a class derived from UnifaceComponent. This class is translated, by the Java call-in, into C calling standards which can be understood by the Java call-in interface. The Java interface then passes this information on to Uniface, which calls the operations corresponding to the Java methods.