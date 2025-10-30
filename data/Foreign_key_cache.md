[📋 Table of Contents](../toc.md)

---

# Foreign Key Cache

Uniface uses a foreign key cache when retrieving if a foreign entity is painted; that is, an up or one entity is painted inside the down or many entity.

In the figure, DEPARTMENT is a foreign entity: 

Figure 1. Foreign entity  
![Graphical content.](../images/foreignentity.png)

Before generating a Select on a foreign key when fetching an occurrence of the many entity into the component, Uniface first checks the foreign key cache to see if the data for the foreign entity is already present in the component. This can greatly improve performance if the user retrieves multiple occurrences of the outermost entity for which the foreign key does not change. 

For example, if you retrieve PERSON occurrences with a foreign key link to DEPARTMENT, for people located in the same department as the previously fetched one, the Select for the DEPARTMENT data comes from the foreign key cache, instead of from the database. 

A Select operation from cache is much faster than going to the database. The foreign key cache is completely automatic. 

**Related Information**  

Format of Overflow Tables