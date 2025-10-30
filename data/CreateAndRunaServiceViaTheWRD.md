[📋 Table of Contents](../toc.md)

---

# Create and Run a Test Service on iSeries

For testing purposes, create a service and a form that can call the service. The purpose is to create a test service that can be used as a Web service on iSeries.

  1. On Windows, start the Uniface Development Environment and create a model, entity, some fields, and a key for the entity. It does not matter what the names are or how many fields you use.

  2. Create a service named WEBSRV with one operation named callin that contains the following simple Proc:
         
         operation callin
         params
            string parmin : in
            numeric parmout: out
         endparams
         
         parmout = $length(parmin)
         putmess "WEBSRV: %%parmin%%%"
         return (parmout)
         end; callin

  3. Compile this service.

The location of the compiled service depends on your configuration. For example, if you have redirected websrv.svc in the [FILES] section of your client IDF assignment file, the file websrv.svc will be created on your iSeries (file SVC, member WEBSRV, if you have not specified another name in wasv.asn). Otherwise, use FTP or iSeries Navigator to move this file onto your iSeries.

  4. Make the component signature available to the Uniface for iSeries installation.

The location of the signature depends on your configuration. For example, if you are using URR files to deploy descriptors and signatures, run idf.exe /urr on your Microsoft Windows client. If you redirected udesc.urr in your assignment file, then it will be created directly on your iSeries. Otherwise, use FTP or iSeries Navigator to move this file onto your iSeries.

At this point, the service file websvc.svc and its signature (in the udesc.urr file) should be available to the Uniface for iSeries installation.

  5. For a front end to call the service, create a form with three edit boxes named TF1, TF2 and D1, and a command button.

  6. In the Detail trigger of the command button, add the following Proc:
         
         activate "WEBSRV".callin(TF1, TF2)
         D1=$status

  7. Compile and test this form, which activates the service on the iSeries because you have redirected the activate of the WEBSRV service to your iSeries.

  8. In the TF1 field, enter an arbitrary string and click the command button.

  9. Using WRKACTJOB, press F5 repeatedly and notice that a USERVER instance is started on your iSeries. After a few seconds, TF2 and D1 should indicate the length of the string you entered.

If this all works, then you have proven that Uniface services will correctly execute with the connection string you entered in web.xml. If not, find out what the problem is and fix it, because if it does not work this way, it will also not work for a Web services client application. If you find that you need to change the $WASV path in the IDF assignment file to get it to work, apply the same change in web.xml as well.

**Related Information**  

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")

Standardized Directory Structure