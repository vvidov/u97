[📋 Table of Contents](../toc.md)

---

# Defining and Using Counters

Use counters to generate unique sequential numbers for your application. 

Counters are stored in libraries. They can be referenced and set using the numset and numgen.

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use the USYS library for your counters. Do not change the values of counters stored in the USYS library.

  1. To define a counter:

     1. Choose Deployment ► Tools ► Counters. 

If you have not already specified a library during the current session, select the library. 

The Define Counter form is displayed.

     2. Select a counter or click New and enter a Name.

The name must be unique in the library.

     3. Enter the [Counter Value](COUNTER_VALUE.md "Tthe value from which Uniface starts counting the first time the counter is used."). 

  2. To define a counter in another library, choose File ► Open.

  3. To delete a counter, in the the Define Counter form, select the counter you want to delete and choose Edit ► Delete Counter. 

![Caution icon](../images/caution_icon.jpg)Caution:

Be careful when deleting counters, because Uniface cannot detect whether you have used the counter in an application. Do not delete counters in the USYS library.

  4. To set a named counter to a value, use numset.

For example, you can initialize a counter to zero at the beginning of a day. If you do not use numset to set the counter, the numgen instruction takes the counter value as the starting point to generate a new unique number.

  5. To manipulate counters, use the numgen instruction. numgen has the counter name, the library name, and the amount by which the counter should be incremented (the default is one). The result of the numgen instruction is returned to [$result](result.md "Return the result of certain Proc statements and tree widget events.")

**Related Information**  

numgen

numset