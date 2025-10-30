[📋 Table of Contents](../toc.md)

---

# selectcase

Define a block of conditional case selections. 

selectcase MatchExpression

{case Expression1{,Expression11 {, Expression1N} }

    ... zero or more Proc statements ... 

{case Expression2{,Expression21 {, Expression2N} }

    ... zero or more Proc statements ... 

... 

{elsecase

    ... zero or more Proc statements ... } 

endselectcase

## Switches

  * casemarks the beginning of a conditional block of Proc code to be evaluated

  * elsecasemarks the Proc code to be executed if none of the case expressions match MatchExpression.

  * endselectcasemarks the end of the case definitions

## Parameters

MatchExpression, Expressionexpressions that evaluate to any data type. Data type conversion may be performed to allow a proper comparison to be made. For more information, see [Data Handling in Proc](Handling_data_in_Proc.md "The Proc language enables you to convert data from one type to another, perform arithmetic operations, extract data values, and perform string substitution. Uniface carries out implicit type conversion whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types. The Proc language also provides a number of functions that allow you to convert from one data type to another.")..

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The selectcase statement defines a series of conditional blocks of Proc code. Each block is defined as a case.

The MatchExpression is compared to the Expressions on each case statement in turn. If MatchExpression=Expression is TRUE, the Proc statements in that block (up to the next case, elsecase, or endselectcase statement, are executed). If no Expression matches MatchExpression, the elsecase clause is executed. 

If several cases are to be handled in the same manner, you can put multiple expressions on the case statement. For example:

     selectcase vCase
       case 1, 2, 3
       Proc code
       case 4
      Proc code
       elsecase
    Proc code
    endselectcase

A selectcase/endselectcase block is equivalent to the following if/endif block: 

if (MatchExpression=Expression 1 )

    ... 

elseif (MatchExpression=Expression 2 )

    ... 

... 

elseif (MatchExpression=Expression n )

    ... 

else

... 

endif

The following example illustrates the possibilities of the selectcase statement: 

     selectcase $1
       case "" ;an empty string
          message "$1 is empty"
       case "ABC" ;a string
          message "$1 is ABC"
       case "abc" ;a string
          message "$1 is abc"
       case 'a*' ;a syntax string
          message "$1 matches syntax a*"
       case "DEF%%$2XYZ%%%" ;a string
          message "$1 is DEF%%$2XYZ%%%"
       case 123 ;an ordinary number
          message "$1 is 123"
       case 1.23e_+13 ;a floating point number
          message "$1 is 1.23e_+13"
       case MYFIELD.MYENTITY ;a field with value "abc"
          message "$1 is abc"
       case $date ;a date
          message "$1 is today"
       case $date + 7 ;a date
          message "$1 is one week from today"
       elsecase
          message "$1 is not what we expected"
    endselectcase

Table 1. History Version |  Change  
---|---  
9.5.01 |  Added support for multiple expressions in a single case expression.  

**Related Information**  

[if](if.md "Define an if/endif conditional block.")

[repeat](repeat.md "Define a repeat/until loop.")

while

[Operators](Operators.md "Operators perform arithmetic, relational, logical, string manipulation, struct member dereference, operation dereference, and field indirection operations in Proc instructions.")