# Self-hosting Guide
Please read through this documentation carefully while self-hosting and keeping the code up to date with the latest features and security patches

## Requirements
- [node.js](https://nodejs.org/en) (v16.18.0 or higher)
- [Strapi CMS](https://strapi.io)
- Postgresql (Hosted Locally is recommended)
- MongoDB

## Setting Up the Code
Go to our [Github repository](https://github.com/Draxxx-xoxo/Sailboat) and download the zip or run the command `git clone https://github.com/Draxxx-xoxo/Sailboat` in terminal/command prompt

### Backend
Open terminal to the Sailboat folder and run `cd backend`
Run npm ci, this installs all the packages at the correct version
Copy the .example.env file and rename it to .env and fill in the database information and bot token.

```
#Discord Token
sailboat_token=ADD_TOKEN_HERE
sailboat_clientID=ADD_CLINET_ID_HERE
admin_guild_id=YOUR_GUILD_ID

#Database
user=USERNAME
host=localhost
db=sailboat
passwd=DB_PASSWORD
port=5432
```

### API
Make sure that postgresql has been installed locally or running on a server.
In the Sailboat folder on terminal, run `cd API` 
Run `npm ci` to install the required packages
Create an `.env` file with the following

```
HOST=0.0.0.0
PORT=1337
APP_KEYS=
API_TOKEN_SALT=
ADMIN_JWT_SECRET=
JWT_SECRET=
```

You are to leave everything blank except the host and port
Lastly run `npm run develop`

This should create all the required tables for the bot to function properly