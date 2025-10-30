[📋 Table of Contents](../toc.md)

---

# /plg

Puts messages in the specified log file.

/plg=LogFIle

## Parameters

LogFilename of a log file in which to place Uniface messages, including warnings and errors

## Use With

Any Uniface application, such as idf, urm, udeploy

## Description

The /plg switch enables you to use a log file without having an assignment file. If an assignment file is used, /plg overrides $PUTMESS_LOG_FILE in the assignment file, if present.

**Related Information**  

$PUTMESS_LOG_FILE