[📋 Table of Contents](../toc.md)

---

# Quick Select

Retrieve Uniface objects using retrieve profiles and add them to the UAR.

You can retrieve Uniface objects (but not files in the file system) and add them to the deployment archive list. 

![Note icon](../images/note_icon.gif)Note: Objects are not actually added to the UAR until you click Archive on the Define Deployment Archive form.

## Buttons

  * Clear Allclear the form.

  * Select Allinsert the retrieve profile character * (GOLD *) in every field on the form. This profile character matches all characters in each objects name, so it represents retrieve all.

  * Add to Archiveretrieve all objects that match the profile characters of their respective fields on the form, and store them in the archive list. 

  * Close exit the form.

## How to

  1. For each type of object that you want to add, enter a retrieve profile in the object field and click Add to Archive.

  2. To clear the form for a new query, click Clear.

  3. When you have completed adding objects. click Close to return to the Define Deployment Archive  form. 

**Related Information**  

[Retrieve Profile Characters](PROFILE_CHARACTERS.md "A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.")