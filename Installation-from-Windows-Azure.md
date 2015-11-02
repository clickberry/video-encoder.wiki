#Installation from Windows Azure

1. Install Clickberry Encoder from Azure Marketplace.

2. Go to Azure Management Portal, select installed VM and go to *Endpoints* tab.

3. Open up the HTTP 80 port for VM so you can connect to Clickberry Encoder using your Browser.

    ![](../blob/master/wiki/images/http80.png?raw=true)

4. Open a Browser and go to DNS name specified by corresponding Cloud Service containing VM.

    ![](../blob/master/wiki/images/browse.png?raw=true)

5. First time you open Clickberry Encoder in browser you will be redirected to Settings page to specify required parameters:
    * *ServiceBus Connection String* (service bus connection for internal communication)
    * *Storage Connection String* (BLOB storage service connection for storing videos)
    
    ![](../blob/master/wiki/images/settings.png?raw=true)

    You can find connection strings in corresponding services in your Azure Management Portal. Set your connection strings and click *Save*.

6. You will be redirected to home page with video upload form and code samples.

7. You can start using Clickberry Encoder through [Web UI](../wiki/#web-ui) or [API](../wiki/#api).

8. If you have any questions [contact us](../wiki/#contacts).