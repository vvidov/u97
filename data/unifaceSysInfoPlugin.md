[📋 Table of Contents](../toc.md)

---

# Uniface System Information Plug-in

The Uniface System Information plug-in is automatically bundled into every Uniface mobile app. You can use it to retrieve included third-party licenses so that they can be displayed to the user.

uniface.sysinfo.getLicenses()

## Returns

Returns a JavaScript Promise, which is resolved with the license information as parameter. The information is a Javascript array of objects, each object containing licensing information for a specific included library. 

Table 1. Returned Promise Object  Name  |  Description   
---|---  
library |  Name of the third-party library included in the app  
license |  Name of the third-party license  
library URL |  URL where the third-party library is located  
license URL |  URL where the full text of the license is located.  
attribution |  Human-readable string that gives credit to source of the included library.  
  
For example, for Apache Cordova, getLicenses() returns something like:

    [
      {
       "library":     "Apache Cordova",
       "license":     "Apache License 2.0",
       "library URL": "
       "license URL": "
       "attribution": "Apache Cordova\nCopyright 2012 The Apache Software Foundation\n\nThis product includes software developed at\nThe Apache Software Foundation ()."
      }
    ]

## Example: Using the Plug-in

     uniface.sysinfo.getLicenses().then( 
        function(e) { alert(e[0].library + " has license " + e[0].license)); }
    );

**Related Information**  

[Promises](promisesInJS.md "A promise is a placeholder for the return value of an operation that has been called asynchronously. It enables you to specify subsequent actions to be performed with that value when it is eventually received.")

[DSP Component Instances](dspComponentInstances.md "DSP component instances differ from those of other components in that they are splita non-persistent part runs on the server, and a persistent part runs on the browser. Communication between the two parts is asynchronous, via HTTP requests and responses over the internet. Uniface automatically handles communication and synchronization.")