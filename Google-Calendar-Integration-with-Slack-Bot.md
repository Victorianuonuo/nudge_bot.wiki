## Prerequisites
1. GOOGLE_CLIENT_ID: Google API Credentials
2. GOOGLE_CLIENT_SECRET: Google API Credentials
3. DOMAIN: Your domain name

Instructions on how to get Google Calendar API key can be found [here](https://medium.com/@karanbhomia/integrating-google-calendar-api-to-web-app-using-serverless-node-js-functions-part-1-of-2-8a176595110b). The instructions also show why we need to deploy the app online and get a domain name for Google Calendar API.

## Access process: OAuth 2.0 
To allow users to get access from Slack, we need to use OAuth 2.0 to achieve so. 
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
