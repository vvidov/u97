[📋 Table of Contents](../toc.md)

---

# Configure Uniface Router Recovery

If the Uniface Router fails for some reason, it is automatically restarted. 

To configure Uniface Router recovery on Microsoft Windows:

  1. From the Start menu, choose Program Files ► Administrative Tools ► Services.

  2. Select the Uniface Router service (Uniface9 URouter), right-click and choose Properties.

  3. In the Recovery tab, set the properties as desired. 

By default, the properties are set as follows:

Property | Value  
---|---  
First Failure | Restart the Service  
Second Failure | Restart the Service  
Subsequent Failures | Take No Action  
  
These settings ensure that if the Uniface Router stops again within 60 seconds, it is restarted after 30 seconds. If it crashes a second time in 60 seconds, it is not restarted. 

**Related Information**  

Configure Uniface Router Recovery on Unix