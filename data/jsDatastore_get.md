[📋 Table of Contents](../toc.md)

---

# get() 

Retrieves a specified JSON document from client-side storage.

uniface.datastore.get(DocId )

Example: uniface.datastore.get('mydoc')

## Arguments

DocIdthe identifier of the JSON document that you want to retrieve. 

##  Return Value 

Returns a JavaScript Promise object. If the promise is resolved, the specified JSON document is returned. For example:

     {
      "_id": "mydoc",
      "_rev": "1-A6157A5EA545C99B00FF904EEF05FD9F"
      "title": "Rock and Roll Heart",
    }

Otherwise, an error is returned. For more information, see [Promises and Errors](jsUniface_Datastore_05BEE5EE084D4644A81B1613F76B553E.html#reference_05BEE5EE084D4644A81B1613F76B553E__section_D533E760F31042E891861ADA140FF622).

## Example: Using get()

Assuming the data has been stored in a local database under the _id songs_dsp, the following code retrieves the data from local storage, and loads it into the current DSP instance: 

     // Look for the doc with id 'songs_dsp' and load its data to the current instance.
    uniface.datastore.get('songs_dsp').then(function (vData) {
      uniface.getInstance().setData(vData.title);
    }).catch(function (err) {
      console.log(err);
    });

**Related Information**  

Client-Side Data Storage

Promises