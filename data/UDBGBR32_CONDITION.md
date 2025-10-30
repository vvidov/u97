[📋 Table of Contents](../toc.md)

---

# Condition

Conditional expression that can be handled by the $condition Proc function. 

If you want the breakpoint to occur only if a specific condition occurs, enter a conditional expression; for example, $status=-1, or $procerror=-11, or any other condition that evaluates to TRUE or FALSE. 

The Debugger does not compile the conditional expression, so you cannot use compile time constants, including Proc error constants. You must enter literal values, such as the -1 and -11 in the preceding example. 

**Related Information**  

[$condition](condition.md "Return the result of evaluating a conditional expression.")