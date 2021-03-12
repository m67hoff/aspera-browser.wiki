## Hosting Aspera Connect local/internal 
(e.g. run behind restricting firewall) 

#### :wrench: Beta version: docu and setup currently under work!

### Download ConnectSDK 
Download the newest Connect SDK (zip file)  from IBM Fixcentral:  https://www.ibm.com/support/fixcentral/ 

The best way is to search for "connectsdk":

![](img/fixcentral_seach.png)

(at time written this [direct link](https://www.ibm.com/search?lang=en&cc=us&facetTabs=fixes&tabType[0]=support&origin=fc&q=connectsdk) worked.)

### Provide ConnectSDK on internal Webserver 
I recommend a **separate (real) Webserver**, but for small installations you could use the same node.js server that provides aspera-browser. 

Unpack the connectsdk zip and store it in the .../webapp/connect/ folder of your asperabrowser installation.
( probably  `.../node_modules/asperabrowser/webapp/connect/` )

![](img/connect_copy.png)

### reference your ConnectSDK in webappconfig.json

edit `webappconfig.json` and point the `connectInstaller` property to your local webserver url: 

(changing from `"//d3gcli72yxqn2z.cloudfront.net/connect/v4"`  to `"//connect/v4"`)

#### webappconfig.json:
``` json
{
    "app": {
        "logLevel": "INFO",
        "...":,
        "connectInstaller": "//connect/v4"
    },
}
```