[📋 Table of Contents](../toc.md)

---

# remove()

Deletes the specified JSON document from the local database.

uniface.datastore.remove(Doc)

uniface.datastore.remove(_id: String,Rev)

## Arguments

  * DocJSON document to remove.

  * DocIdidentifier of the JSON document to delete, in the format _id:String (or Doc._id)

  * Revrevision of the JSON document to delete, in the format _rev: String (or Doc._rev)

##  Return Value 

Returns a JavaScript Promise object with the response. For example: 

     {
        "ok": true
     }

Otherwise, an error is returned. For more information, see [Promises and Errors](jsUniface_Datastore_05BEE5EE084D4644A81B1613F76B553E.html#reference_05BEE5EE084D4644A81B1613F76B553E__section_D533E760F31042E891861ADA140FF622).

## Example: Using remove()

There are two ways to specify the JSON document to be deleted from client-side storage:

Specify the whole document

     uniface.datastore.get('mydoc').then(function(doc) {
      return uniface.datastore.remove(doc);
     }).then(function (result) {
      // handle result
     }).catch(function (err) {
       console.log(err);
     });

Specify the document ID and revision

     uniface.datastore.get('mydoc').then(function(doc) {
      return uniface.datastore.remove(doc._id, doc._rev);
     }).then(function (result) {
      // handle result
     }).catch(function (err) {
      console.log(err);
     });

**Related Information**  

Client-Side Data Storage

Promises