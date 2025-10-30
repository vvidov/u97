[📋 Table of Contents](../toc.md)

---

# Data Retrieval on Rdb

## Stepped Hitlist

Stepped hitlists are supported. Ten hits are returned in each step. 

## where Clause

The where clause of the read Proc statement is supported. All text between the double quotation marks (") is inserted into the select statement. 

## selectdb 

Rdb handles the selectdb statement in all circumstances. Be careful with the count function as it causes a separate select to be made for every field named in the selectdb statement. The same happens if you use the selectdb statement with no functions at all (that is, you are transporting the last found value of the field or fields). This can affect performance considerably. It is much faster to use the count function in a separate selectdb statement for each field you want to count, and _not_ to combine _any other functions_ with count in these statements. 

## Asterisk (*) in Retrieve Profile

The asterisk (*) wildcard character in a retrieve profile usually means 0-n characters. For fixed-length character fields in Rdb, however, the asterisk behaves differently. This is because pattern matching is performed with the SQL LIKE operator, and this operator treats trailing spaces in fixed-length character fields as significant characters. 

The following is an example to explain this behavior. Suppose we have a fixed-length character field defined as five characters long, containing the value abc. Rdb treats this value as abc , with two trailing spaces, making a total length of five characters. A selection like *bc or a*c will fail because the last position in the field is a space, and not c. 

For wildcard searches in fixed-length character fields, it is recommended that you append an asterisk to your retrieve profile; in the above example, use *bc* or a*c* instead. Although this retrieve profile may return more records than required, you can be certain that it will return the abc record. By not placing * at the end of the profile, you can specify the exact character on which a field must end. For example *c means that * must match four characters and the field must end in c. 

![Note icon](../images/note_icon.gif)Note:  Rdb behaves in this way with fixed-length character fields only. Retrieve profiles containing the wildcard characters in other storage formats work as expected. 

**Subtopics**

  * SQL Support on Rdb  

  * [Accessing Rdb from 3GL](AccessingRdbFrom3GL.md)  
You can establish a connection to Rdb with the U4.1 connector and the service functions provided by the RDB connector for use by 3GL routines. 

**Related Information**  

[Data Retrieval](DBMS_driver_logic_when_retrieving.md "Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist.")

[Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")