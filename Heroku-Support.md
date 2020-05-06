## Heroku Support

To interact with Heroku from the terminal you will need to install the Heroku CLI [here](https://devcenter.heroku.com/articles/heroku-cli)

You can find the basic commands needed to interact with Heroku [here](https://dashboard.heroku.com/apps/domad/deploy/heroku-git)

### Deploying to Heroku

`note: You should not be pushing to Heroku unless the feature you are adding is completely finished.`

For when we have a build that needs to be deployed to Heroku you will do the following:

1. Make sure that master is up to date with the features you want to deploy
2. From Terminal:
   1. Check out the master branch: `git checkout master`
   2. Deploy to Heroku: `git push heroku master`
3. From Heroku.com
   1. **I am actually unsure how to do this. If you know how please add the instructions here**

Deploying can take a few minutes since it needs to create a production build of the frontend every time. See the application structure below for more details.

### Monitoring Heroku

Make sure you have connected to DoMAD in the Heroku CLI: `heroku login`

Viewing heroku logs: `heroku logs` <br>
Viewing heroku logs live: `heroku logs --tails`

### Application Structure

The structure of the application is laid out where the root folder contains a package.json which Heroku uses to build the frontend and deploy the backend. The backend and frontend do not run together on Heroku. Instead, the front end is built into a production build and the backend in ran. The backend processes input and forwards anything frontend related to the production build.

Environment variables for DoMAD are set in the Heroku server settings under Config Vars. Variables found here are:
 - CHECK_HEROKU: Checks if we are running on Heroku or development
 - EMAIL_PASSWORD: Password to the DoMAD email
 - EMAIL_USERNAME: DoMAD email
 - MONGODB_CONNECTION_STRING: String used to connect to the MongoDB server