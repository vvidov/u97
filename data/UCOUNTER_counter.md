[📋 Table of Contents](../toc.md)

---

# Counters

Counters are variables used by numgen and numget Proc statements to generate unique sequential numbers

## Description

Use counters to generate unique sequential numbers for your application. Although can define a counter and its initial value declaratively, you can manipulate it and set the value procedurally in Proc.

The numgen instruction takes the counter value as the starting point to generate a new unique number. You can use numgen to specify the counter to use and the amount by which the counter should be incremented (the default is one).

You can set the initial value of the counter using the numset Proc statement, for example, to initialize a counter to zero at the beginning of a day.

Uniface counters are maintained in UOBJ.TEXT on the path $UUU.

**Subtopics**

  * [Defining and Using Counters](DEFINING_COUNTERS.md)  
Use counters to generate unique sequential numbers for your application. 

**Related Information**  

[numgen](numgen.md "Increment the value of the specified counter.")

[numset](numset.md "Initialize the value of the specified counter.")