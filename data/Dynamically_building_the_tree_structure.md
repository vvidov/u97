[📋 Table of Contents](../toc.md)

---

# Dynamically Building the Tree Structure

The initial tree structure that you define can be overridden at run time by data stored in the application model. You can activate operations in services to retrieve the relevant data and build the ValRep list dynamically.

To dynamically build the tree structure:

  1. Draw the tree widget on a form and define its properties.

  2. Define a service with operations that retrieve the necessary data from the database entities and define the ValRep list for the tree widget.

  3. Call the service and operations from the Execute trigger of the tree widget form. 

For example:
         
         ; trigger _Execute 
         variables
           string BASICSETTINGS
         endvariables
         
         activate "TRESERV".BLDBASIC(BASICSETTINGS)
         $valrep(TREFLD.DUMMY) = BASICSETTINGS
         $ORIGPROP$ = $properties(TREFLD.DUMMY)
         clrmess
         edit

  4. Define a Detail trigger for the tree widget field, and use getitem and [$result](result.md "Return the result of certain Proc statements and tree widget events.") to determine actions and values of events triggered by the widget.

For examples, see [Using $result in the Tree Widget](result_and_the_tree_widget.md "In the tree widget, events are triggered when a user expands or collapses items in the Tree View, opens or closes items in the List View, or double-clicks items in either view. When this happens, both the Detail and the Value Changed triggers are activated. When the Detail trigger is activated, it automatically fills $result with values that contain information about the event or events that have just occurred. You can therefore use $result to find out which event was triggered and program the appropriate action in the Detail or Value Changed triggers.")) and [Example: Detail Trigger for Tree Widget](DetailTriggerForTree.md).

![Caution icon](../images/caution_icon.jpg)Caution:

Be careful about using $valrep or $fieldvalrep within the Detail trigger to dynamically fill a tree widget field with data, especially if the tree widget has a List View. The normal behavior of these functions is to open each item in the List View, which activates the Detail trigger for each open, causing a loop, unless you have provided Proc code to intercept or trap this situation. It is best to build the complete tree once, for instance in the Execute trigger, then use only the extended $fieldvalrep functionality to update it. For details, see Tree.

  5. Define a local entry that ensures that the ValRep list is built correctly. 

For example, the following local entry is for a tree field:
         
         entry LP_GETSTRUCTURE
         params
            string WHICH: IN
            string STRUCTURE: OUT
            string NODETYPE: OUT
            string COLUMNDATA: OUT
         endparams
         
         getitem/id STRUCTURE, $valrep(TREFLD.DUMMY), WHICH
         if(STRUCTURE = "")
            getitem/id STRUCTURE, $fieldvalrep(TREFLD.DUMMY), WHICH
         endif
         ; get the type to which the selected item belongs
         getitem NODETYPE, STRUCTURE, 2
         ; get the data of the first column of the selected item
         getitem COLUMNDATA, STRUCTURE, 3
         done
         end ; entry LP_GETSTRUCTURE

  6. Define the Value Changed trigger, writing Proc code to get the items from the ValRep list depending on the selected tree items. 

For example:
         
         ;ValueChanged trigger of tree widget field
         variables
           string PARENT
           string ITEMVALREP
           string TEXT
         endvariables
         
         call LP_GETSTRUCTURE(LAST.DUMMY,$PARENTSTRUCTURE$,PARENT,TEXT)
         
         ITEMVALREP = ""
         selectcase PARENT
            case "ORGANISATION"
            ; if tree item type ORGANISATION is selected
               activate "TRESERV".BLDORG(TREFLD.DUMMY, ITEMVALREP)
               ; build parent structure for organisation
               $fieldvalrep(TREFLD.DUMMY) = "0=;%%ITEMVALREP"
               ; fieldvalrep contains parent structure
            case "DEPARTMENT"
               activate "TRESERV".BLDDEP(TREFLD.DUMMY,ITEMVALREP)
               $fieldvalrep(TREFLD.DUMMY) = "0=;%%ITEMVALREP"
         endselectcase
         end; trigger _ValueChanged

  7. Compile and test.

**Subtopics**

  * [Using $result in the Tree Widget](result_and_the_tree_widget.md)  
In the tree widget, events are triggered when a user expands or collapses items in the Tree View, opens or closes items in the List View, or double-clicks items in either view. When this happens, both the Detail and the Value Changed triggers are activated. When the Detail trigger is activated, it automatically fills $result with values that contain information about the event or events that have just occurred. You can therefore use $result to find out which event was triggered and program the appropriate action in the Detail or Value Changed triggers.
  * [Example: Detail Trigger for Tree Widget](DetailTriggerForTree.md)  

**Triggers**  

Execute

[Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")

Value Changed

**Proc**  

getitem

[$result](result.md "Return the result of certain Proc statements and tree widget events.")

**Related Information**  

[Defining and Updating ValRep Lists for the Tree Widget](Define_the_ValRep_list_for_the_tree_widget.md "The items listed in a tree widget typically represent a nested ValRep list. You can populate the initial list when defining the widget properties in the component editor. To make changes to the list, you must use Proc to update or rebuild the list.")