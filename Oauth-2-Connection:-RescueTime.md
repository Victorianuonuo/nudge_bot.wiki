## Prerequisites
1. RescueTime ID and ResueTime secret: Contact [RescueTime](https://www.rescuetime.com/contact) to set up an Oauth2 application. You will have to send them your domain name. After a few weekdays, they will give you the secret and id for Oauth2 connection. 
2. npm install [Passport-RescueTime ](https://github.com/bencmbrook/passport-rescuetime) to integrate RescueTime authentication in the chatbot application. 

## Access process: OAuth 2.0
After the user connects their account via Oauth2, an access token will be created. That access token must be included in each API request. The user can revoke access to a service at any time.
