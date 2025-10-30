[📋 Table of Contents](../toc.md)

---

# Run the Service as a Web Service

## Before You Begin

Create a Uniface service. For more information, see [Create and Run a Test Service on iSeries](CreateAndRunaServiceViaTheWRD.md "For testing purposes, create a service and a form that can call the service. The purpose is to create a test service that can be used as a Web service on iSeries.")..

At this point, the service runs correctly on the iSeries, but it is not a Web service yet. For this, a .wsdl file is needed that describes the interface of WEBSRV to Web Services clients that wish to invoke it. 

  1. Create the .wsdl by running idf.exe on Windows with the following command line:

idf.exe /sto /mwr=ws WEBSRV

This creates a file named websrv.wsdl in the current directory.

  2. Configure the WRD to use this file.

You must move the file to the WEB-INF/wsdl directory and (re)build and (re)deploy the wrd.war file. For more information, see [Configure the WRD and Create a wrd.war File on iSeries](Create_a_WAR_file.md "The IBM WebSphere Application Server can deploy applications that are in the form of a .war file \(or an .ear file\). The Uniface Web Request Dispatcher \(WRD\) servlet is not in this format, so it must be packaged into a .war file.")..

  3. Check that the Uniface Soap Request Dispatcher (SRD, included in the WRD jar file) can access it by starting a Web browser and entering:

In your browser, you should see the contents of the wsdl file. This proves that the SRD was able to access the file. If you get an error message, then the SRD was not able to access it, so check that the wsdl file is in the correct place and that it is included in the wrd.war file.

At this point, the service is a Web service and can be invoked by Web Services clients.

  4. If you want to test it with Uniface Web services call-out on Windows, you can import the Web service wsdl by running idf.exe:
         
         idf.exe /sti /mwr=ws 

This command reads the wsdl provided by the SRD on your iSeries and creates a SOAP signature called WEBSRVSERVICE.

  5. Use the same test form you created above to test it. Alter the Proc in the command buttons Detail trigger:
         
         activate "WEBSRVSERVICE".callin(TF1, TF2)
         D1=$status

  6. In the [DRIVER_SETTINGS] section of the IDF assignment file idf.asn, add SOP = U1.0

  7. Start the IDF again, and recompile and test your form in the same way as before. 

This time, when you click the button, IDF acts as a Web Services client and the following occurs:

     * It retrieves the wsdl for WEBSRV from the SRD

     * Uses it to construct a SOAP message

     * Sends it to the iSeries HTTP server

     * The Websphere Application Server runs the SRD

     * The SRD forwards the request to the UROUTER

     * The UROUTER starts a USERVER process

     * The USERVER instance carries out the process