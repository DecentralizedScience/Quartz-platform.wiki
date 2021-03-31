The process for running the platform in a server is pretty much the same as the one described in the [README.md](https://github.com/DecentralizedScience/Quartz-platform/blob/main/README.md) for running it locally. It is just necessary to take a couple of considerations.

## Requisites
To install and run this application in the server you will need:
* [git](https://git-scm.com/) (to clone the repository)
* [node](https://nodejs.org) and [npm](https://www.npmjs.com/)
* [Nodemon](https://www.npmjs.com/package/nodemon)
* A text editor, such as [nano](https://www.nano-editor.org/)
* A [PayPal developer account](https://developer.paypal.com/home)

For instance, in a CentOS server:
```
sudo dnf install git -y

curl -sL https://rpm.nodesource.com/setup_10.x | sudo bash -
sudo yum install nodejs

npm install -g nodemon

sudo yum install nano
```

## How to run this repo
First, clone the repository. Then, enter the directory and install the dependencies:
```
cd Quartz-platform
npm install
```

### Setup
In the [PayPal developer's dashboard](https://developer.paypal.com/developer/applications) create a business sandbox account and a REST API app linked to said account. This app will have a certain `client-id` and a `secret`. Use those to generate an access token:
```
curl -v https://api-m.sandbox.paypal.com/v1/oauth2/token \
   -H "Accept: application/json" \
   -H "Accept-Language: en_US" \
   -u "<client-id>:<secret>" \
   -d "grant_type=client_credentials"
```

Note that the access token has a limited lifetime, so it must be generated and copied to the configuration file every time the prototype is started.

You also need a `Paypal-Partner-Attribution-Id`, that can be obtained by contacting the PayPal support team.

After that, copy `serverConfig.json.example` in `serverConfig.json` and set the `Attribution-Id`, the `access-token` and the `client-id`.
```
cd src
cp serverConfig.json.example serverConfig.json
nano serverConfig.json
```

Lastly, the code in the repository is configured to work locally, so there is one more thing that has to be changed.

In `src/App.js` the lines 31 and 45 contain references to the server, which is supposed to be running in `localhost:9000`. Change `localhost` to the IP of yor server.
```
31     return fetch('http://<server-ip>:9000/my-server/create-order?amount='+amount, {

45     return fetch('http://<server-ip>:9000/my-server/capture-order/' + data.orderID, {
```

Once everything is set up, the application can be run.


### Run the server
To run the server, open the src directory and run `nodemon`:
```
cd src
nodemon server.js
```

### Run the web app
To run the web app, you have to open a new server session in another console terminal, for both the server and the web app must be running at the same time.

Then, to run the web app, run:
```
npm start
```

The web app can now be accessed from any browser, at the port 3000 of the server. Everything will be running and connected to PayPal.


## Running the platform in the main net
The previous considerations are for running the platform in the PayPal sandbox (for testing and prototyping).

The process for running a live application in the main net are similar, but the calls have to be done to the main API, instead if the sandbox one.

### Setup
In the [PayPal developer's dashboard](https://developer.paypal.com/developer/applications) create REST API Live app linked to your account. This app will have a certain `client-id` and a `secret`. Use those to generate an access token:
```
curl -v https://api-m.paypal.com/v1/oauth2/token \
   -H "Accept: application/json" \
   -H "Accept-Language: en_US" \
   -u "<client-id>:<secret>" \
   -d "grant_type=client_credentials"
```

The next steps are the same as in the sandbox case.

Once everything is done as described in the previous section, `src/server.js` has to be modified to connect to the actual API instead of the sandbox one. The lines 33 and 82 make calls to the sandbox API. Delete "sandbox" from the url so the calls are made to the actual API:
```
33     request.post('https://api-m.paypal.com/v2/checkout/orders', {

82     request.post('https://api-m.paypal.com/v2/checkout/orders/' + OrderID + '/capture', {
``` 

Once everything is set up, the application can be run.

The steps are the same as in the Sandbox example.