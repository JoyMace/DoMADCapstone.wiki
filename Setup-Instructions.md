# Setup Instructions

## setup

- Clone this repo 
- From `/code` run: `npm install`
- From `/code/client` run: `npm install`
- setup MongoDB so that it is running on localhost
  - Frontend team don't worry about this

## Running

To launch the website you will need to run the servers for Express and React. These will need to be running concurrently.

(Express) In one terminal:
- From `/code` run: `node app.js`
- This will start an node.js express server on port 5000

(React) In another terminal:
- From `/code/client` run: `npm start`
- This will start a React server on port 3000
- After this starts, React will open the website in a new browser tab
  - If not go to localhost:3000

## Other

More information about file structure see [README](https://github.com/JoyMace/DoMADCapstone/blob/master/README.md) <br>
More information about the backend see [backend resource](https://github.com/JoyMace/DoMADCapstone/wiki/Backend-Resources)