[📋 Table of Contents](../toc.md)

---

# put() 

Creates or updates the specified JSON document in offline storage.

uniface.datastore.put(Doc)

Example: uniface.datastore.put({_id:'myDoc',title:'Heroes'})

## Arguments

Doca JSON document that contains:

  * The document identifier: _id:String

  * Any other data to be stored: Name: String. 

##  Return Value 

Returns a JavaScript Promise object with the response. This includes a revision marker _rev:String.

Otherwise, an error is returned. For more information, see [Promises and Errors](jsUniface_Datastore_05BEE5EE084D4644A81B1613F76B553E.html#reference_05BEE5EE084D4644A81B1613F76B553E__section_D533E760F31042E891861ADA140FF622).

## Description

Whenever a data object is created or updated, a new version of the document is created. It is distinguished from other versions by a revision marker that is automatically added to the document as a field _rev: String. The revision marker contains a unique random number that is updated each time the data object is updated, and is added to the response. 

When updating Doc, you must specify the revision to update: _rev:String. For more information, see [Creating and Updating Data](offlineStorage_C3F27C650F20462FB2AC0E76DD2A074D.html#concept_C3F27C650F20462FB2AC0E76DD2A074D__example_842F9D7B668C4A83A760F2060019C316).

## Example: Using put()

Creating a JSON document in offline storage

When create a new document in client-side storage, you only need to specify the document identifier and the rest of the data to be stored:

     Uniface.datastore.put({
      _id: 'mydoc',
      title: 'Heroes'
     }).then(function (response) {
      // handle response
     }).catch(function (err) {
      console.log(err);
     });

Updating a JSON document in offline storage

When updating an existing document, you must first retrieve it using uniface.datastore.get, so that you have the revision number. You can then update the document, providing the document identifier, the revision, and the data to be modified:

     uniface.datastore.get('mydoc').then(function(doc) {
      return uniface.datastore.put({
        _id: 'mydoc',
        _rev: doc._rev,
        title: "Let's Dance"
      });
     }).then(function(response) {
      // handle response
     }).catch(function (err) {
      console.log(err);
     });

**Related Information**  

Client-Side Data Storage

Promises