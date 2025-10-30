[📋 Table of Contents](../toc.md)

---

# setData()

Load component data from a JSON stream into the specified uniface.Instance object.

ComponentInstance.setData(JsonStream);

Example: this.setData(vData);

## Arguments

JsonStreamJSON stream containing serialized component information created by getData().

## Return Value

None

## Description

The setData() function enables you to load data that has been stored and then retrieved from a local datastore (using the uniface.datastore APIs), into a component instance. This enables you to load data that has already been downloaded without returning to the server, or to load modified data that was modified while there was no server connection prior to uploading it to the server. It is especially useful in mobile applications.

## Example: Using setData()

Assuming the data has been stored in a local database under the _id songs_dsp, the following code retrieves the data and loads it into the current DSP instance: 

    uniface.datastore.get('songs_dsp').then(function (vData) {
      uniface.getInstance().setData(vData.title);
    });

Version |  Change  
---|---  
9.7.03 G304  
10.02.01 |  Introduced  
  
**Available On**  

[uniface.Instance](jsUniface_Instance.md "The uniface.Instance object provides access to selected properties and methods of the component instance that it represents.")

**Related Information**  

[Disconnected Record Sets](Disconnected_record_sets.md "Disconnected record sets provide a way for components to maintain and share data and its state \(such as whether the data has been modified\) even when a connection to a database is not available. They are typically used for communication between web components \(server pages and web services\) and are usually implemented as XML, JSON, or Uniface Structs.")

[getData()](jsUniface_getData.md "Serialize the component data from the specified component instance into a string with JSON content.")

[uniface.datastore](jsUniface_Datastore.md "The uniface.datastore API provides access to the local browser-based database used for client-side data storage.")