# 1. Install MongoDB(Community Edition)
**1. Download the community Edition [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)**

**2. Just keep everything default it should look something like the below image**

![](https://images.dayzapi.dev/MongoDB/step1.PNG)


**3. Once installed Run the installer and follow the prompts keeping everything default**


**4. a. Confirm the installation, by opening MongoDBCompass**

![](https://images.dayzapi.dev/MongoDB/step4.PNG)


**4. b. Click connect**

![](https://images.dayzapi.dev/MongoDB/step5.PNG)


**4. c. (if you don't get any errors you are good to go)**


***


# 2. Install Webservice
**1. Download the latest windows release from [https://github.com/daemonforge/DayZ-UniveralApi/releases](Releases)**


**2. Copy `dayzwebservice-win.exe` into its own folder to make sure your files are organized**


**3. Right Click Run As Administrator (Or you might get some errors with it binding to the ports)**

![](https://images.dayzapi.dev/MongoDB/step6.PNG)

**4. When it first runs it will give you the server auth token make sure to copy that for later**

![](https://images.dayzapi.dev/MongoDB/step7.PNG)

   * _If you lose the AuthToken you can still get it from the config.json that will be generated in the folder_


***


# 3. Open Firewall port 443

**1. Open up "Windows Firewall with Advanced Security"**

![](https://images.dayzapi.dev/MongoDB/step8.PNG)


**2. Go to "Inbound Rules"**

![](https://images.dayzapi.dev/MongoDB/step9.PNG)


**3. Click "New Rules"**

![](https://images.dayzapi.dev/MongoDB/step10.PNG)


**4. Choose "Port"**

![](https://images.dayzapi.dev/MongoDB/step11.PNG)


**4. Choose "TCP" and enter Port "443"**

![](https://images.dayzapi.dev/MongoDB/step12.PNG)


**5. Just Click Next (Keeping all Defaults) till you get to the last prompt to enter a name call it Something like "API Webservice"**


**6. Click Finish**


## Check if its working
### Check your API
**1. [reqbin.com](https://reqbin.com/) - Change to POST and use your server `https://[SERVERIP]/Status`**
* if you see this then it is working!
```json
{
    "Status": "ok",
    "Error": "noauth"
}
```