[📋 Table of Contents](../toc.md)

---

# Functions

The Proc programming language provides many functions to access or manipulate data or return information about the status of the structure editor.

For example, Proc functions can be used to:

  * Request certain values (status request functions) 

  * Set or reset values ($instancemod, $fieldcheck, $occcheck, $batch, $hide, $disable, and $check) 

  * Inspect a value ($previous and $next) 

  * Convert data from one format to another ($number, $syntax, $date, $datim, and $clock) 

  * Set startup shell variables ($keyboard, $variation, and $language) 

  * Return and set values of Uniface status and result codes ($status, $procerror, and $result) 

  * Set the cursor ($prompt) 

For more information, see Proc: Functions. 

## Examples or Proc Functions

     $1 = $entname ; name of the current entity
    $2 = $fieldname ; name of the current field
    TOTAL = $hits(DOCUMENTS) ; size of the hitlist for DOCUMENTS
    CURRENT_TIME = $clock ; current time

## Using Functions in Expressions

A Proc function can be used as an operand in an expression or as an argument in another function. This mechanism is often used in global Procs, so that the Proc code is not tied to a particular field name. For example: 

     $1 = $number($fieldname)

## Assigning Values to Functions

Some functions can have a value assigned to them. For example: 

     $formtitle = "This is my form"

This mechanism is used to assign the language and library for a startup shell. For example, the Application Execute trigger often contains statements similar to these: 

     $language = "USA"
    $variation = "TECH_PUBS"

## Setting Logical Values

The Proc instructions set and reset can be used with some functions that take logical values. For example: 

     set $check

**Subtopics**

  * User-Defined Functions  
In Uniface, it is possible to create user-defined functions that can be used in the Proc language just as any other function.