[📋 Table of Contents](../toc.md)

---

# getIndex

Returns the current index that this occurrence has in the array of occurrences returned by getOccurrences() on its parent entity.

Return =OccurrenceObject.getIndex()

## Arguments

None.

## Return value

Returnoccurrence index that this occurrence currently has. 

## Exceptions

The following exceptions may be thrown:

  * uniface.InvalidDataObjectException

## Description

The occurrence index may change as the result of responses to server requests, or because occurrences were created or deleted in the browser using Occurrence API calls. 

![Note icon](../images/note_icon.gif)Note: Use this function with caution. Each time the getIndex function is called, it cycles through all the occurrences to calculate its index position, which can result in slow performance. 

**Available On**  

uniface.Occurrence