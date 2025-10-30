[📋 Table of Contents](../toc.md)

---

# Active Path Processing Example

In this example, it is possible to predict what happens when a user moves from FIELD1.A to FIELD2.B in a form.

  * The active path changes from A/FIELD1 to A/B/FIELD2. 

  * The first node in the path (A) remains unchanged. Therefore, no data validation triggers are activated for this node. (Rule 1)

  * The second node in the path (FIELD1) changes. The declarative checking is done, then the appropriate data validation trigger is activated. (Rule 2) This is the Leave Field trigger. (Rule 3)

  * No more data validation triggers are activated (Rule 3). 

  * The Occurrence Gets Focus trigger of entity B is then activated (Rule 4). 

Figure 1. Form Z Data Structure  
![Form Z Data Structure](../images/pl16d3.jpg)

The user now modifies the data in FIELD2.B, then uses the ^DETAIL function, thereby activating the Detail trigger, which is defined as: 

    trigger _detail
       $prompt = FIELD4
    end; trigger _detail 

Before the user uses ^DETAIL, the active path is A/B/FIELD2. After the cursor has been repositioned, the active path is A/C/D/FIELD4. 

  * The active path changes from A/B/FIELD2 to A/C/D/FIELD4. 

  * The first node in the path (A) remains unchanged, so no data validation triggers are activated for this node. (Rule 1)

  * The second node in the path (B) changes, so declarative checking is done, then the appropriate data validation triggers are activated (Rule 2). These the Leave Field trigger and then the Leave Modified Occurrence trigger (Rule 3). 

  * The Occurrence Gets Focus triggers of entities C and D are then activated (rule 4). 

  * The Occurrence Gets Focus trigger of C is activated first, then the Occurrence Gets Focus trigger of D (rule 5).