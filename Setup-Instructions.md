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

*For Frontend Team*
- It is important that you comment out the following code in order to not have issues with react trying to communicate with the backend:
  - Error caused without commenting: `Proxy error: Could not proxy request /express_backend from localhost:3000 to http://localhost:5000/`
  - In `code/client/src/App.js`: Comment out:

```
componentDidMount() {
      // Call our fetch function below once the component mounts
    this.callBackendAPI()
      .then(res => this.setState({ data: res.express })) 
      .catch(err => console.log(err));
  }
    // Fetches our GET route from the Express server. (Note the route we are fetching matches the GET route from server.js
  callBackendAPI = async () => {
    const response = await fetch('/express_backend');
    const body = await response.json();

    if (response.status !== 200) {
      throw Error(body.message) 
    }   
    return body;
  }; 
```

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

## Common Problems

- When running `npm install` if you get any errors, try deleting `package-lock.json`

## Other

More information about file structure see [README](https://github.com/JoyMace/DoMADCapstone/blob/master/README.md) <br>
More information about the backend see [backend resource](https://github.com/JoyMace/DoMADCapstone/wiki/Backend-Resources)