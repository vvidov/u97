[📋 Table of Contents](../toc.md)

---

# Client-Side Data Storage

Uniface dynamic server pages support client-side storage of data in a browser-based database, which makes it possible to save data locally when there is no connection to the server. This can be useful when you want to display read-only information that has previously been downloaded, or to save modified data until it can be synchronized or uploaded to the server.

## Supported Databases and Browsers

Data is stored locally using a browser-supported database standard, such as PouchDB, IndexedDB or WebSQL The choice of database is transparently handled based on the platform and browser. 

  * PouchDB is an open-source JavaScript database that is designed to run within the browser, and can synchronize it with CouchDB and compatible servers.

  * IndexedDB is a transactional database embedded in the browser that stores data as JSON objects. It is supported by most modern browsers.

  * WebSQL is a deprecated database standard that uses SQLite as an underlying database. It is still commonly used in all Safari browser versions and iOS versions. 

![Note icon](../images/note_icon.gif)Note: Client-side data storage is not supported for Internet Explorer 8 or 9.

## JavaScript APIs

The Uniface JavaScript API provides a number of functions that make it possible to save data from a DSP to an offline datastore, and retrieve and load it into a specified DSP. 

  * uniface.Instance.getData()serialize data from a component instance into a string with JSON content. The data includes reconnection properties that mark any data that is new, changed, or deleted, so that its state can be restored and eventually synchronized with the server. For more information, see [getData()](jsUniface_getData.md "Serialize the component data from the specified component instance into a string with JSON content.").

  * uniface.Instance.setData()load data from a JSON string into the specified component instance. For more information, see [setData()](jsUniface_setData.md "Load component data from a JSON stream into the specified uniface.Instance object.").

  * uniface.datastore.put()create or update the specified JSON document in local storage. For more information, see [put()](jsDatastore_put.md "Creates or updates the specified JSON document in offline storage.").

  * uniface.datastore.get()retrieve a specified JSON document from local storage. For more information, see [get()](jsDatastore_get.md "Retrieves a specified JSON document from client-side storage.").

  * uniface.datastore.remove()delete the specified JSON document from local storage. For more information, see [remove()](jsDatastore_remove.md "Deletes the specified JSON document from the local database.").

## Data Versions

Data to be stored must be formatted as a JSON document. Whenever a data object is created or updated, a new version of the document is created. It is distinguished from other versions by a revision marker that is automatically added to the document as a field _rev: String. The revision marker contains a unique random number that is updated each time the data object is updated. The revision marker is added to the response and can be used to update the document. 

## Example: Creating and Updating Data

The following example demonstrates the use of the API to create and update a simple data object, and it shows how you can address specific versions of the document.

     weboperation datastore
     javascript
    
       // Specify the data object and mandatory doc id
       var docid = 'doc_32';
       var docObject = {
         _id: docid,
         name: 'Bob',
         age: 23,
         profession: 'Designer'
       };
    
       // Create the document (= JSON object) with id: docid
       uniface.datastore.put(docObject).then(function (response) {
    
         // Get the revision marker from the response:
         var versionNewDoc1  = response.rev;
    
         // Get the newly created document
         uniface.datastore.get(docid).then(function (doc) {
    
           // Get the doc version from the _rev field
           var versionNewDoc2  = doc._rev;
    
           // Currently, versionNewDoc1 == versionNewDoc2  
    
           // Update the document with new age, and specify the current version 
           docObject.age = 26;
           docObject._rev = doc._rev;
           uniface.datastore.put(docObject).then(function (response) {
    
             // Get the new revision marker
             var versionUpdatedDoc  = response.rev;
    
             // Get the first version of the document 
             uniface.datastore.get(docid, {'rev': versionNewDoc1}).then(function (doc1) {
                
               // Display the doc.age in the console 
               console.log(doc1.age); // 23 shows that the first version of the doc was fetched 
    
               }).catch(function (err) {
                    console.log(err);
               });
    
              // Get the second version of the document
              uniface.datastore.get(docid, {'rev': versionUpdatedDoc}).then(function (doc2) {
    
                // Display the doc.age in the console 
                console.log(doc2.age); // Result: 26 shows that second version of doc was fetched 
    
                }).catch(function (err) {
                    console.log(err);
                });
    
            }).catch(function (err) {
                 console.log(err);
            });
    
          }).catch(function (err) {
              console.log(err);
          });
    
      }).catch(function (err) {
           console.log(err);
      });
    
     endjavascript
     end

**Related Information**  

Uniface Mobile Apps

Uniface Web Applications