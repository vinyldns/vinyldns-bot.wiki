## Testing with Slack

To test with Slack you can create yourself a sandbox workspace
* [Create a Workspace]
* [Create a Bot App]
* [Install the App]
* [Get the API Token]

### Create a Workspace
Go to [Slack](https://www.slack.com)  
Click `Create Workspace`  
![01_create_ws.png](img/1_create_workspace.png)


Enter your email  
![02_enter_email.png](img/2_register_email.png)


Name your workspace  
![3_name_workspace.png](img/3_name_workspace.png)


Create the initial channel  
![05_name_initial_channel.png](img/05_name_initial_channel.png)


Skip adding invites  
![06_add_invites.png](img/06_add_invites.png)


Click `Let's Go`  
![07_create_complete.png](img/7_create_complete.png)

---
### Create a Bot App

Go to the Slack app with newly created sandbox workspace  
Go to `Administration->Manage apps`  
![10_manage_apps.png](img/10_manage_apps.png)  
Click the `Build` button in the upper right  
![11_build_app.png](img/11_build_app.png)  
Click [Basic app setup](https://api.slack.com/authentication/basics)  
![12_basic_api_setup.png](img/12_basic_api_setup.png)  
Scroll **all the way to the bottom** and choose [Create a classic Slack
app](https://api.slack.com/apps?new_classic_app=1)  
![13_create_classic_app.png](img/13_create_classic_app.png)  
Name the app  
![14_create_app.png](img/14_create_bot_app.png)  
Click `Bots` to add a bot
![15_create_bot_user.png](img/15_create_bot_user.png)  
Click `Add Legacy Bot User`
![16_add_legacy_bot.png](img/16_add_legacy_bot.png)  
Name the bot  
![17_name_legacy_bot.png](img/17_name_legacy_bot_online.png)

---
### Install the App

To make the bot active, we need to install it ot our workspace. Choose
`Install App`.
![18_choose_install_app.png](img/18_choose_install_app.png)  
Click `Install App to Workspace`
![19_install_app.png](img/19_install_app.png)  
`Allow` the bot permissions ![20_allow_app.png](img/20_allow_bot_app.png)

---
### Get the API Token

Once the app is installed you can get the API token. You want the `Bot
User Oauth Access Token`. ![21_get_token.png](img/21_get_token.png)

This token should be passed to the bot as the `HUBOT_SLACK_TOKEN` via an
environment variable. This can  
be done by setting the environment variable, or by using an `.env` file
with Docker Compose.

If you start up the bot with this token, it will appear in the workspace
and you can interact with it.

[Get the API Token]: #get-the-api-token
[Install the App]: #install-the-app
[Create a Bot App]: #create-a-bot-app
[Create a Workspace]: #create-a-workspace
