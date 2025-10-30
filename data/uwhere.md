[📋 Table of Contents](../toc.md)

---

# u_where

Provide a DBMS-independent profile for selection with read and selectdb. 

u_where (SelectionCriteria)

## Parameters

SelectionCriteriaone or more relational phrases with the operands linked by relational operators (<, !=, and so on), connected by logical operators (&, |, and so on). The operand to the left of the operator must be a field in an entity; the operand to the right can be a value.

## Return Values

For more information, see [read](read_1.md "Fetch an occurrence of the hitlist.") and [selectdb](selectdb.md "Calculate aggregate values for specified fields in the database."). 

## Use

Allowed in all Uniface component types.

## Description

The u_where clause is used to specify DBMS-independent selection criteria for a read or selectdb statement. It is not an independent Proc statement. u_where cannot be used with u_condition. 

The SelectionCriteria generated from the u_where clause are passed to the DBMS driver. This data is limited to 8192 bytes. In addition, a maximum of 45 retrieve profile characters can be entered, including those on the u_where clause as well as those entered on the form in a query-by-form action; if the search profile of a single field exceeds 512 bytes, it is truncated to 512 bytes. 

## Selection Criteria

Possible profile characters are always stripped from the SelectionCriteria, with the exception of "*" and "?", which are treated as literals. For example: 

    read u_where (NAME = "A|B")

results in the following SelectionCriteria: 

    NAME = "AB"

In each relational phrase in the selection criteria, the operand to the left of the relational operator refers to a field in an entity. By default, it is to a field in the current entity. To specify another entity, qualify the field name with the entity name, for example, PAY_BY_DATE.INVOICE. If a value is used as the first operand, the criteria will not be evaluated correctly.

The operand to the right of the relational operator determines whether the relational phrase refers to values in the database or in the component. The rules for this are: 

  * If the field following the operator is in the same entity and no substitution or format conversion is applied, Uniface uses the database value of that field when evaluating the statement. 

  * If the field following the operator is not in the same entity, Uniface uses the component value of that field when evaluating the statement. The field must be present in the component. 

  * If the field following the operator is preceded by a string substitution marker (%%) or a format conversion function (for example, $number or $date), Uniface uses the component value of that field when evaluating the statement. 

Figure 1. Using a Database Value from the Same Sntity in u_where Select Criteria  
![Graphical content.](../images/fig13_11.jpg)

Figure 2. Using Component Values from Two Entities in u_where Select Criteria  
![Graphical content.](../images/fig13_12.jpg)

Figure 3. Using a Component Value with a Function in u_where Select Criteria  
![Graphical content.](../images/fig13_13.jpg)

## Performance Considerations

Although u_where is DBMS-independent (that is, it works with every DBMS supported by Uniface), performance when using u_where can vary greatly. Performance depends both on the way you code the Proc module and on the DBMS you are using. This is because Uniface leaves the evaluation of the statement to the DBMS, where possible; if the DBMS cannot handle this, Uniface does it itself. Leaving it to the DBMS is almost always faster. 

Generally, record-level DBMSs, such as RMS, cannot perform this sort of selection. Instead, the driver and Uniface have to perform the relevant sorting, and, if used in conjunction with selectdb, the aggregate function. In a record-level environment, it is not possible for the DBMS driver to specify a preferred index for selecting records when using selectdb in combination with a u_where clause. Instead, the primary key index is used. If this is not the field you are referring to, you can expect poor performance. 

## Example: read u_where

The following example causes all occurrences of the relevant entities to be retrieved for which the following conditions are true: 

  * NAME begins with 'A'. 

  * SALARY is greater than or equal to 4975. 

    read u_where ((name = "A*") & (salary >= 4975))

## Example: selectdb

The following example retrieves the average salary and the number of employees from the employee database for which the following conditions are true: 

  * The employees salary is less than or equal to 4975. 

  * The employees age is less than or equal to 25. 

The resulting average salary value is loaded into the field AVERAGE.DUMMY and the total number of occurrences is loaded into the field TOTAL.DUMMY. (Note the use of the continuation markers to improve legibility.) 

    $3 = 4975
    selectdb (ave(SALARY), count(NAME)) %\
       from EMPLOYEE %\
       u_where ((SALARY <= $3) & (birthdate <= $date(01-01-1972)) %\
       to (AVERAGE.DUMMY, TOTAL.DUMMY)

## Example: read u_where 2

The following example shows how to use a global variable to supply a clause value to the read statement. The global variable is called $$NAME, the field being selected on is called FNAME: 

    read u_where (FNAME = "%%$$name")

**Related Information**  

[read](read_1.md "Fetch an occurrence of the hitlist.")

[selectdb](selectdb.md "Calculate aggregate values for specified fields in the database.")

[u_condition](ucondition.md "Provide a DBMS-independent profile for selection.")

[Logical Operators](Logical_operators.md "Logical operators take two conditions as operands, and return a Boolean value that expresses whether one, both, or none of the conditions is true.")