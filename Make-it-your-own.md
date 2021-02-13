_Now when you met Jack, you **loved him so much** that you wanted him to be in your servers as well._

Here's how you can be Jack your own❤️, _yes your very own_


***
### Creating a Bot Application

1. Head to [Discord's Developer Portal](https://discord.com/developers/applications) and create a **New Application**
2. Now it's time to name your bot! We call him **Jack**, hit Create once you read the terms and conditions and agree to it.
3. (Optional) You can edit the bot's description and other details.
4. Yayyy! Its almost done, to give the bot a life, click Bot on the left sidebar. Then click "Add Bot", Hit "Yes, do it!" once you confirm!
5. You can now access the bot's page on the developer portal, and under the **Bot tab**, use the "Click to Reveal Token" button under your bot username – or, simply click "Copy" and the token will be copied to your clipboard directly.


### Forking Jack and Hosting it

Pre requisites:
* [Node.JS](https://nodejs.org/)
* [NPM](https://www.npmjs.com/)

1. Fork this repository to make this your own (make sure you link back to us with proper credits)
2. Make a .env (environment file) and place the environment variables:
        * DATABASE_URI       => Database URI for all events, polls etc.
        * EVENT_DATABASE_URI => Event Database URI 
        * DISCORD_TOKEN      => Your discord token which you got from Discord Developer Portal
        * XYZ_WEBHOOK_TOKEN  => KZILLA.XYZ API Token to use KZILLA.XYZ
        * LOGGER_CHANNEL_ID  => The Logger Channel ID where Jack will log all the certificate logs
        * OPERATOR_ROLE_ID   => Role ID which is capable of using Mod Jack Commands>
3. Install all the dependencies using command `yarn`
4. Build the Typescript files using command `yarn dev`
5. Deploy it to a server (Refer Section _Deployment_)


### Adding Jack to your server

Pre requisites:
* A Discord Server

1. First, fetch your bot's _**client ID**_ back from the "General information" tab.
2. Head to the following URL, replacing CLIENT_ID_HERE with the ID you grabbed above:
`https://discord.com/oauth2/authorize?scope=bot&permissions=0&client_id=CLIENT_ID_HERE`
3. Refer [Link](https://discord.com/developers/docs/topics/oauth2#bots) for more information
4. You'll be see a dialog box that asks for your consent, explaining what's necessary to attach the bot to your server. Select the right server from the dropdown, and click Authorize!
5. Wohooo! Now Jack is all yours!🔥

### Deploying to Heroku
1. Create an account on [Heroku](https://id.heroku.com/login)
2. Go to the [Heroku Dashboard](https://dashboard.heroku.com/apps)
3. Go to the deploy section, select GitHub connect to the GitHub repo that you just forked
4. (Optional) Enable Automatic Deploy from master branch so that whenever you push to master, the changes get deployed automatically
4. Under Resources, deselect web and activate the worker as Discord Bot doesn't need a web interface.
5. Go to Settings tab, find the Config Variables section, and add a new option. Add all the environmental variables that we defined in the .env file.
6. All set! Your bot is live and active. Check the logs for the same.

