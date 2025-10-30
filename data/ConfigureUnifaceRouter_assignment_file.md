[📋 Table of Contents](../toc.md)

---

# Configure the Uniface Web Application Server on iSeries

In the web.xml file, the last element in the connection string is the UST used by the Uniface Router to start a Uniface Server. It is set to wasv by default. The [SERVER] section of the Uniface Router's assignment file has an entry for wasv, such as the following:

    wasv = userver -asn=wasv.asn

The Uniface Router (UROUTER) starts a new Uniface Server (USERVER) instance when it receives its first request for UST wasv. The USERVER uses the assignment file wasv.asn. This assignment file does not need any special settings for Web enablement, but it does require the settings and paths or file redirections that your service requires to run correctly. The service of this example returns the length of a string. For information on creating this service, see Create and Run a Test Service on iSeries.

For classic deployment, you can edit your client IDF assignment file and redirect the service file (in this example, websrv.svc) and the udesc.urr file to your iSeries, using the same UST wasv in your connection string that you use in web.xml. You can also use other methods to get these files onto your iSeries, such as using FTP or the iSeries Navigator.

  1. For the purposes of this example, if you have $TEST_MODE_COMPONENTS, $SEARCH_DESCRIPTOR, or $SEARCH_OBJECT in your assignment file, temporarily comment them out.

  2. Add an entry to the [SERVICES_EXEC] section:
         
         [SERVICES_EXEC]
         WEBSRV $WASV:WEBSRV

  3. Add an entry to the [PATHS] section:
         
         [PATHS]
         $WASV TCP:iSeriesNetworkName+Port|User|Pass|wasv

where the contents of this WASV setting must be the same as what you entered in web.xml, except for the following:

     * Replace UV8: by TCP:

     * If you used the literal localhost in web.xml, replace it with the actual network name of your iSeries

For example:
    
    $WASV TCP:myAS400+13001|userver|userver|wasv

  4. Optionally, you can cause the .svc file to be created on the iSeries.

Add the following to the [FILES] section:
         
         [FILES]
         websrv.svc   $WASV:websrv

With this setting, the .svc file will be created on the iSeries when you compile it. Otherwise, you can use FTP or iSeries Navigator to move this file to the iSeries.