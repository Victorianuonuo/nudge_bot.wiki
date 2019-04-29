This is a developer guide for **Slack chatbot**. This chatbot focuses on productivity and trying to find ways to help users focus on their tasks as well as their weekly goals.
The chatbot integrates with **Google Calendar** and **RescueTime**.

## Slack Chatbot Setup
See the [instructions](https://medium.com/@alexstroulger/how-to-build-a-slackbot-600635b12a38) here.

## Server Setup
We use Node.js and [heroku](https://devcenter.heroku.com/articles/getting-started-with-nodejs) for this project.
<br>
To avoid free edition Heroku fell asleep, write code below to keep the server awake.
```javascript
setInterval(function() {
    https.get(process.env.DOMAIN);
    console.log("keepwake");
}, 300000); // every 5 minutes (300000)
//This is for the wake process, mongthly quoto limited
```

## Database Setup: MongoDB
See the [instructions](http://fredrik.anderzon.se/2017/01/17/setting-up-a-free-mongodb-database-on-mlab-and-connecting-to-it-with-node-js/) here.

## Oauth 2.0 Connection 
* [Oauth 2.0 Connection: RescueTime](https://github.com/Victorianuonuo/nudge_bot/wiki/Oauth-2.0-Connection:-RescueTime)
* [Oauth 2.0 Connection: Google Calendar](https://github.com/Victorianuonuo/nudge_bot/wiki/Oauth-2.0-Connection:-Google-Calendar)
* [Oauth 2.0 Connection: Slack](https://github.com/Victorianuonuo/nudge_bot/wiki/Oauth-2.0-Connection:-Slack)

## Features
* Weekly goals 
* Short focus
* Distraction 

## Utilities
* [GIFs](https://github.com/Victorianuonuo/nudge_bot/wiki/Utility:-GIFs)
* [Scheduled Tasks](https://github.com/Victorianuonuo/nudge_bot/wiki/Utility:-Scheduled-Tasks)
* Quick Reactions