# Setup Instructions

## setup

- Download and install [Node.js](https://nodejs.org/en/download/)
  - [Installing via package manager](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions-enterprise-linux-fedora-and-snap-packages)
- Clone this repo 
- From `/code` run: `npm install`
- From `/code/client` run: `npm install`

*For Backend Team*
- Install and setup [MongoDB Community Edition](https://docs.mongodb.com/guides/server/install/)
  - MongoDB should be running on localhost

## Running

To launch the website you will need to run the servers for Express and React. These will need to be running concurrently.


(Express) In one terminal:<br>
*For Backend Team* 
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