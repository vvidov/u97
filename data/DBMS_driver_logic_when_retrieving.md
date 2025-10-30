[📋 Table of Contents](../toc.md)

---

# Data Retrieval

Every DBMS connector recognizes the same set of connector I/O requests. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. Uniface uses the Select request to create a partially built hitlist called a stepped hitlist. 

The most commonly used connector I/O requests include: 

  * S Selectselect a group of occurrences that match the retrieve profile: it can include wildcards. The connector returns the hitlist, possibly in steps, and can return data if the select cache can be used. 

  * F Fetchreturn the data for a single occurrence. If necessary, the connector interface includes a mode indicating that the occurrence should be locked. 

  * U Updateupdate the data for an existing occurrence in the DBMS. 

  * W Writeinsert a new occurrence into the DBMS. 

  * D Deletedelete an existing occurrence from the DBMS. 

When retrieving data from a DBMS, Uniface uses the Select and Fetch connector I/O requests to locate the desired database occurrences and to bring the data into the component. When a request is made for data, either by the user or by a Proc instruction, the connector interface issues the Select request. The DBMS connector responds to this request by locating the requested occurrences in the database, using the retrieve profile as the argument. 

If no matching occurrence is found, the retrieve process stops and no more calls are made to the DBMS connector in the current attempt to retrieve data. If only one occurrence is found, Uniface sends a Fetch request to the DBMS connector to bring that occurrence into the form. 

**Subtopics**

  * Retrieval Processing  
Data is retrieved from the database when the user enters a retrieve profile (that is, a search string) in the desired fields and then enters ^RETRIEVE. Alternatively, Proc code can be used to assign retrieve profiles to the desired fields in a component. When retrieving data from the database, Uniface selects the required data with the Select connector request, and fetches it into the component with the Fetch connector request. 
  * Stepped Hitlists  
Uniface uses the Select request to create a partially built hitlist called a stepped hitlist. This mechanism ensures that a limited number of occurrences are fetched from the database, even though a large number of occurrences match the retrieve profile entered by the user. 
  * Foreign Key Cache  
Uniface uses a foreign key cache when retrieving if a foreign entity is painted; that is, an up or one entity is painted inside the down or many entity.

**Related Information**  

Database Connector Requests