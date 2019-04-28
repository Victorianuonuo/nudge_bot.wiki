## Prerequisites
1. RescueTime ID and ResueTime secret: Contact [RescueTime](https://www.rescuetime.com/contact) to set up an Oauth2 application. You will have to send them your domain name. After a few weekdays, they will give you the secret and id for Oauth2 connection. 
2. npm install [Passport-RescueTime ](https://github.com/bencmbrook/passport-rescuetime) to integrate RescueTime authentication in the chatbot application. 

## Access process: OAuth 2.0
After the user connects their account via Oauth2, an access token will be created. That access token must be included in each API request. The user can revoke access to a service at any time.

### Trigger
There should be a starting point to allow users to begin the process. For our Slack chatbot, simply give users a button to click on to start the process.
```javascript
function authenticate(slackID){
    bot.postMessage(slackID, 'Please click the following button to activate your account' , {
    as_user:true,
    "attachments": [
        {
            "fallback": "activate",
            "actions": [
                {
                    "type": "button",
                    "text": "connect",
                    "url": process.env.DOMAIN + '/apikey/googlecalendar/oauth?auth_id='+slackID
                }
            ]
        }
    ]
    });
}
```
This is a function to generate a link button in Slack chatbot. The Slack button format could be seen [here](https://api.slack.com/docs/message-buttons). The url should be what you have defined in the Google API interface. In order to map each user's access token to their Slack IDs (slackID), we will add a new query after the url.