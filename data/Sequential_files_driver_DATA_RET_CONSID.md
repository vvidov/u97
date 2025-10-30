[📋 Table of Contents](../toc.md)

---

# Data Retrieval on SEQ

When opening sequential files, Uniface attempts to establish both read and write access. If this fails, Uniface opens them with read-only access. Users can read data, but any attempt to update the data causes the appropriate warning or error message to be returned. 

Because SEQ is based on system-dependent I/O calls, it is not possible for the connector to distinguish between violation of read-only access and any other I/O error. If users have read-only access and they try to write to a sequential file, inappropriate messages can result, including bad file number, or occurrence no longer exists. 

![Caution icon](../images/caution_icon.jpg)Caution:

It is strongly recommended that you do not use text files for Uniface system information because no locking is available at any time, and text files should be used by single users only. 

The Retrieve Sequential trigger is not supported.

**Related Information**  

[Data Retrieval](DBMS_driver_logic_when_retrieving.md "Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist.")

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")