[📋 Table of Contents](../toc.md)

---

# Events and Triggers

An event can be part of another event, thereby activating cascaded processing.

For example, leaving a field can also be part of the set of events comprising a higher-level event. If a modified field is a primary or candidate key field, the Validate Key and Leave Modified Key triggers have to be activated at the appropriate time. 

In addition, any data modification by the end user means that the occurrence has been modified, so the Validate Occurrence and Leave Modified Occurrence triggers must also be activated at the appropriate time. 

Figure 1. Events can be Subsets of Other Events  
![Graphical content.](../images/singleeventscanbe.jpg)