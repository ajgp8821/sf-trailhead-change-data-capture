# Salesforce DX Project: Next Steps

Now that you’ve created a Salesforce DX project, what’s next? Here are some documentation resources to get you started.

## How Do You Plan to Deploy Your Changes?

Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

## Configure Your Salesforce DX Project

The `sfdx-project.json` file contains useful configuration information for your project. See [Salesforce DX Project Configuration](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_ws_config.htm) in the _Salesforce DX Developer Guide_ for details about this file.

## Read All About It

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)

## Platform event trailhead URL

- [Platform Events/Change Data Capture, CDC](https://trailhead.salesforce.com/es-MX/users/arvindkyadav/trailmixes/platform-events-change-data-capture)

## Connect Postman

- [Quick Start: Connect Postman to Salesforce](https://trailhead.salesforce.com/content/learn/projects/quick-start-connect-postman-to-salesforce)

  ### Set Up Your Org

  - Set Up Cross-Origin Resource Sharing in Salesforce
    1. In your Trailhead Playground, from Setup, in the Quick Find box, search for and select **CORS**.
    2. In the Allowed Origins List, click **New**.
    3. Enter `https://*.postman.com` as the Origin URL Pattern.
    Click **Save**.
    4. Select **CORS** again.
    5. Click **New** and enter `https://*.postman.co` (note the .co domain extension) as the Origin URL Pattern.
    6. Click **Save**.

  ### Set Up and Connect Postman

  - Sign Up for Postman and Create a Workspace
    1. [Sign in](https://identity.getpostman.com/login?continue=https://www.postman.com/) to your Postman account or [sign up](https://identity.getpostman.com/signup) for an account.
    2. Select the **Workspaces** menu.
    3. Select **Create Workspace**.
    4. Click **Next**.
    5. Name your workspace `SalesforceCollection`.
    6. For Select workspace type, select **Internal**.
    7. Click **Create**.
  
  - Fork the Salesforce Collection
    1. Open the public [Salesforce Developers](https://www.postman.com/salesforce-developers/workspace/salesforce-developers) workspace to create a fork of the Salesforce APIs collection.
    2. In Collections, select **Salesforce Platform APIs** to expand it.
    3. <!-- markdownlint-disable-line MD033 --> Click <img src='./src/images/fork.png' width='45' alt="Fork"> to create a fork of the collection.
    4. For Fork Label, enter `MySalesforceAPIFork`.
    5. Keep **SalesforceCollection** as the Workspace.
    6. Click **Fork Collection**.
  
  - Verify the clientId Variable

    When a collection is forked, Postman may overwrite some variables if they are deemed sensitive. You need to check and verify that the proper clientId variable got forked, and if not, update it in your forked collection.

    1. In your new Postman collection, click the **Variables** tab.
    2. Look at the Value for **clientId**.
    3. Verify that the value is set to `3MVG98_Psg5cppyYCmk1gZNC25o00SXpgpodlS29IZ6pXiHkt3xuPa5qIjBTtEgdsiMuIWVN_8F0jnwEtbDh4`.
    4. If not, update it.
  
  - Authorize Your Org

    You need to authenticate with Salesforce to access the APIs. Authentication grants you an access token that's valid for a certain duration. Repeat this process whenever your access token expires.

    1. Be sure you're logged in to only one Trailhead Playground in your browser.
    2. In Postman, under Collections, **Salesforce Platform APIs** should be selected.
    3. Be sure **No Environment** is selected.
    4. The Authorization tab should be open.
    5. Auth Type should be **OAuth 2.0**.
    6. Click **Get New Access Token**.

        📋 If you're not logged in to a Trailhead Playground or Salesforce org, a browser tab opens with the Salesforce login screen. Enter the username and password you saved in step 1 to log in.

    7. Click **Allow** to let the “Salesforce Platform APIs Collection for Postman” access your Trailhead Playground.
        <!-- markdownlint-disable-line MD033 --> <img src='./src/images/allowAccess.png' alt="">

    8. A success message appears briefly, and then you're redirected to the Manage Access Tokens dialog.
        <!-- markdownlint-disable-line MD033 --> <img src='./src/images/manageAccessTokens.png' alt="">
    9. Verify that the instance_url points to your Trailhead Playground.
    10. Copy the instance_url to use in step 12. Be sure to copy only the URL with no extra characters.
    11. Click **Use Token**.
    12. Open the **Variables** tab.
    13. In the _endpoint row, VALUE column, paste the instance_url value that you copied in step 9.

  - A Quick Connection Test

    Let's verify that the connection is working.

    1. In Collections, select **Salesforce Platform APIs** to expand it.
    2. Select **REST** to expand it.
    3. Select **GET Limits**.

        Limits opens in the main panel.
    4. Click **Send**.
        <!-- markdownlint-disable-line MD033 --> <img src='./src/images/sendPostman.png' alt="">
    5. Verify that the status is 200 OK.

        In Settings, you may need to turn Follow Authorization header configuration ON to retain authorization header when a redirect happens to a different hostname.
        <!-- markdownlint-disable-line MD033 --> <img src='./src/images/followAuthorizationHeader.png' alt="">

    You've successfully authenticated with Salesforce. Now you can use other requests in the collection.
  
  - Post an Account

    You just pulled some data from the org. Let's try adding some new data to the org.

    1. Under REST, select **SObject**, and then select **POST SObject Create**.
    2. Open the **Params** tab.
    3. Under Path Variables, in the SOBJECT_API_NAME row, VALUE column, enter `Account`.
    4. Open the **Body** tab.
    5. Replace the body text with this code:

        ```json
        {
          "Name": "Postman",
          "BillingState": "CA"
        }
        ```

    6. Click Save.
        <!-- markdownlint-disable-line MD033 --> <img src='./src/images/savePostman.png' alt="">
    7. Click Send.

        Postman returns the id for the new account.
        <!-- markdownlint-disable-line MD033 --> <img src='./src/images/sendPostman.png' alt="">
    8. Verify that the status is 201 Created.

        📋 If you don't get the status 201 Created then you might be signed into a different org. Verify that your instance_url is set to your Trailhead Playground.
    9. Open the authorized Playground.
    10. From the App Launcher (<!-- markdownlint-disable-line MD033 --> <img src='./src/images/appLauncher.png' width='15' alt=""> ), find and open **Accounts**.
    11. Verify that the new account is now there.

    Excellent! You've set up Postman to interact with your org. The Salesforce APIs for Postman collection that you loaded will aid you in your quest to discover the Salesforce APIs.
