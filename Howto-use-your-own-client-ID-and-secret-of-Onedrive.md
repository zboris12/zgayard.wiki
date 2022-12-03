You can use your own client ID and secret in [zgayard](https://zboris12.github.io/zgayard/src/).  
Your client ID and secret will be saved in your browser locally with **encryption**.  
When send to the server of zgayard, they will **NOT** be saved and only used to relay the authorization of the online storage service.

This is a sample of using client ID and secret of Onedrive.
<img src="https://zboris12.github.io/zgayard/src/img/onedrive.png" width="24px" alt="Onedrive" />

### Prepare Onedrive

1. **Access [azure](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade) to register your own application.**
    * Click the ":heavy_plus_sign: New registration".

![Prepare Onedrive Step 1](https://user-images.githubusercontent.com/97102880/205440162-58995f6b-9c19-475e-be8f-df5d22128ee2.png)

2. **Register your application.**
    * Input the name of your app.
    * Select the "Supported account types" which fits your account's type.  
      If your don't know what to select, select the middle one.
    * In "Redirect URI(optional)", select "Web", and input the url of zgayard: https://zboris12.github.io/zgayard/src/
    * Then click "Register".

![Prepare Onedrive Step 2](https://user-images.githubusercontent.com/97102880/205440835-612b4d1d-c120-460b-b14e-d55561126618.png)

3. **Change the settings of authentication.**
    * In the view of application, click the "Authentication" in the left side panel.
    * Check the "Access tokens (used for implicit flows)".
    * Then click "Save".

![Prepare Onedrive Step 3](https://user-images.githubusercontent.com/97102880/205440781-a11ac3d3-df58-4178-8995-8dad8626aa69.png)

4. **Create your client secret.**
    * Click the "Certificates & secrets" in the left side panel.
    * In the "Client secrets(0)", click the ":heavy_plus_sign: New client secret".
    * In the window poped up on the right side, input any words for the description and select any option of expires.
    * Then click "Add".

![Prepare Onedrive Step 4](https://user-images.githubusercontent.com/97102880/205441116-7557def7-f2a1-42f6-9447-0d41918011a5.png)

5. **Get your client secret.**
    * Now in the view of Certificates & secrets, you can get your client secret at the "Value" column.

![Prepare Onedrive Step 5](https://user-images.githubusercontent.com/97102880/205441197-5f72da32-d245-41da-a2ee-01406a8f2c4b.png)

6. **Get your client ID.**
    * Click the "Overview" in the left side panel.
    * Now get your client ID from the "Application (client) ID".

![Prepare Onedrive Step 6](https://user-images.githubusercontent.com/97102880/205441304-ff31c668-d773-4d1f-9e95-2981592a8572.png)

### User your client ID and secret in zgayard

1. **Set your client ID and secret.**
    * In "General Settings", check the "Use my own client id and secret".
    * Input your client ID got from "Prepare Onedrive Step 6".
    * Input your client secret got from "Prepare Onedrive Step 5".

![zgayard step 1](https://user-images.githubusercontent.com/97102880/205440647-93e54a9b-58ff-43ec-8780-c4e73b7fc287.png)

2. **Give permissions to your application.**
    * Accept the confirm of giving permissions to the application.

![zgayard step 2](https://user-images.githubusercontent.com/97102880/205441472-d2e07594-9168-46ec-b586-d620fe513dc0.png)

