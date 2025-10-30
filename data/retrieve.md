[📋 Table of Contents](../toc.md)

---

# Retrieve

Location for handling the processing that should occur after the structure editor function ^RETRIEVE is activated.

Characteristic | Description  
---|---  
Trigger abbreviation| RETR  
Default Proc| udefault.xml The default Proc code contains the retrieve Proc statement.  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values| The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Retrieve trigger is activated by the structure editor function ^RETRIEVE. 

## Description

This trigger is generally used to retrieve data. If you want to allow the user to access only a subset of the available data, place Proc code in this trigger that sets the retrieve profile (by assigning specific values to fields). 

    retrieve
    if ($status <0)
    message "Retrieve did not succeed; see message frame"
    endif

If Proc code in this trigger activates the Read trigger and a negative value in the activated Read trigger is returned, I/O processing is terminated after the Read trigger completes. 

A retrieve statement in this trigger first builds the hitlist for the data (using any profile information provided by way of Proc statements or on the screen), and then activates the entity-level Read triggers for each painted occurrence. 

A retrieve statement builds the hitlist, but only retrieves enough data to populate the form. This has implications when used in conjunction with the erase statement. The erase statement erases only those occurrences that have been retrieved; it does not erase all the occurrences in the hitlist, but only those that have been displayed. 

When the Retrieve trigger is activated, the default single retrieve statement retrieves data only from entity A. To retrieve data for entities B and C, the following Proc code should be placed in the Retrieve trigger: 

    ; trigger: Retrieve
    retrieve
    if ($status <0)
    message "Retrieve did not succeed; see message frame"
    endif
    retrieve/e "B"
    if ($status <0)
    message "Retrieve on B did not succeed; see message frame"
    endif

This ensures that the form is correctly populated with data when the ^RETRIEVE structure editor function is activated. Be aware that the Proc compiler generates the warning that there is no path to entity B. It is your responsibility to define this path if it is required. For more information about painting unrelated entities, see the Uniface online help. 

    ; trigger: Retrieve
    PK.DOC_CODE = "D*"
    retrieve
    if ($status <0)
    message "Retrieve did not succeed; see message frame"
    endif

If you want to restrict the user's access to a range of values, use a u_where clause in the read statement in the Read trigger. See the Read trigger for an example of this. 

## Retrieving Multiple Outer Entities

If you have painted two or more _outer_ entities on a component, you need to include additional retrieve statements. (When you paint two or more outer entities on a component, they are usually unrelated entities, although this is not necessarily the case. Painting related entities outer to each other causes Uniface to assume that the entities are not related; it makes no attempt to locate a relationship in the application model.) 

The default retrieve statement in the Retrieve trigger causes the first outer entity (that is, the top, left-most entity painted) and its related entities to be retrieved. To retrieve any other outer entities, you need to include additional retrieve/e statements in the Retrieve trigger of the first outer entity. 

## Using a Profile to Retrieve a Subset of Data

To cause a form to retrieve a subset of the available data, set the required fields to the restricting values in the Retrieve trigger and then use the retrieve statement to get the data. 

**Related Information**  

[Retrieve Sequential](RetrieveSequential.md "Location for handling the processing that should occur after the structure editor function ^RETRIEVE_SEQ is activated.")