[📋 Table of Contents](../toc.md)

---

# [SETTINGS]

The [SETTINGS] section contains settings that control your Uniface application, such as application appearance, I/O behavior, application environment settings, testing, compatibility settings, and so forth. 

Setting {{=} Value}

## Arguments

  * Setting name of the setting.

  * Valuevalue of the setting. If not specified, the default value is used. See the individual assignment settings for their default values.

## Description

Descriptions of specific settings are provided in the Uniface Reference section. For more information, see [Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")..

## Example: [SETTINGS]

The following example assignment file specifies a number of settings:

    [SETTINGS]
    $CENTURY_BREAK = 05
    $SEARCH_DESCRIPTOR = DBMS_FIRST
    $SEARCH_OBJECT = DBMS_FIRST
    $PUTMESS_LOG_FILE = idf.log

**Related Information**  

[Assignment Settings](Assignments.md "An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")