[📋 Table of Contents](../toc.md)

---

# Triggers for Printing

Much report writing is data-drivenyou might want to print a number of different things in different situations, depending on the data in the report. This involves using conditional Proc code that checks what is happening in the form and directs the print process accordingly.

Table 1. Triggers Used in PrintingTrigger | Remarks  
---|---  
[Execute](Execute.md "Location for implementing the Exec operation, which is the default operation for the activate statement.") | In report components, the Execute trigger should contain a retrieve instruction to obtain data, and a print instruction to start the print process. Note that no edit or display instruction is given because no online edit session of data is necessary.   
[Print](Print.md "Location for handling the processing that should occur after the structure editor function ^PRINT is activated.") | The Print trigger lets you control any print process initiated by the user. You can write Proc code in this trigger which tests for certain conditions (such as the user's privileges), or you can leave it empty and add print processing code in other triggers.   
[Read](Read.md "Trigger for handling the processing that should fetch an occurrence from the database.") | _Never_ use this trigger for anything other than retrieve profiles. Uniface automatically activates the Read trigger when the necessary data is not in the component. This is an automatic process that is mostly outside your influence, so you can never be completely sure when Uniface activates the Read trigger.  The I/O processing is similar for all components. however, in a default print process, Uniface fetches all hits from selected hitlists by automatically firing Read triggers where necessary.   
[Occurrence Gets Focus](OccurrenceGetsFocus.md "Location for handling the processing that should occur after an occurrence gets focus.") | The OGF trigger is used for checks before printing an occurrence. For example, at this level you can decide not to print the occurrence if certain conditions are not met.  Each occurrence that is read is a candidate for inclusion in the print file. Before it is sent to this file, Uniface executes the Occurrence Gets Focus trigger of the entity.   
[Leave Printed Occurrence](Leave_Printed_Occurrence.md "Location for handling the processing that should occur after an occurrence is printed.") | The LPO trigger is used for checks or actions which occur after printing an occurrence. Uniface executes this trigger every time an occurrence of an entity has been printed. Be aware that the occurrence is still active at that point.   
[Lock](Lock.md "The Lock trigger is the location for the lock statement and associated logic. It is activated for cautious and optimistic locking when modifying or writing a database occurrence.") | Uniface activates the Lock trigger if data in an occurrence is modified. If the original data from the DBMS is modified in the form before or during printing, this can lead to lock conflicts which upset printing. If you are sure that you never want to write the data in the form back to the DBMS, you should disable this trigger and disable updates for all entities on the form. To disable updates during printing, create the form with behavior Limited. (Report components have behavior Limited by default.)  
[Frame Gets Focus](FrameGetsFocus.md "Location for handling the event of the frame getting focus \(this is usually when the frame is about to be printed\).") | The Frame Gets Focus trigger in a header or trailer frame is activated when the line in which the frame definition can be found becomes current: For a header frame, as a new page is started. For a trailer frame, as its position at the bottom of the page is reached. For break frames, the printbreak statement implicitly activates the Frame Gets Focus trigger for the break frame named in the Proc statement.   
  
Use the Occurrence Gets Focus, Leave Printed Occurrence, and Frame Gets Focus triggers to control what happens as your report is printed. 

## Trigger Execution Sequence

The sequence of trigger execution follows the component's data structures. In a component containing an outer entity and an inner entity, the global sequence of trigger execution is as follows: 

  1. Execute. The retrieve Proc statement executes the Read trigger of the outer entity. The print Proc statement starts the print process.

  2. Outer Entity: Read. This trigger builds a hitlist and returns to the Execute trigger. 

  3. Inner Entity: Read. This trigger completes the hitlist with occurrences of the inner entity. 

  4. Outer Entity: Occurrence Gets Focus. This trigger executes for each occurrence. If occurrences for the inner entity exist, the inner entity triggers are executed in between Occurrence Gets Focus and Leave Printed Occurrennce of the outer entity. 

  5. Inner Entity: Occurrence Gets Focus and Leave Printed Occurrence. These triggers execute for each occurrence of the inner entity. 

  6. Outer Entity: Leave Printed Occurrence. This trigger executes for each occurrence of the outer entity. 

**Related Information**  

Trigger Activation