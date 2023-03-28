# Federated Identity Lab
## Overview of Steps for the Lab
* Step 1: Create an OAuth “test” app on Github
* Step 2: Configure a Flask webapp on xubuntu-wan that uses the Github OAuth “Test” app
* Step 3: Monitor the OAuth process using Firefox Developer mode
* Step 4: Create an OAuth “prod” app on Github
* Step 5: Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app
* Step 6: Tech Journal and Reflection

## Step 1 - Create OAuth “Test” App in Github
* 💡Before deploying any applications to AWS, we are going to run our application locally.

### OAuth Settings in Github
* Under Settings->Developer Settings,-> OAuth Application, click register a new applicatiobn, create an OAUTH application in Github which will generate
  * A client ID (this is public)
  * A client Secret (guard this like a private key)
  * You will need to specify the Home Page and Callback URL of your application similar to the screenshot below
![image](https://user-images.githubusercontent.com/60114072/228277760-a3bda25e-9204-4f22-8485-ab93b1ed6856.png)

* After you create the OAuth app, select create a client secret

## Step 2: Get your Test environment up and running.  
* Create a Flask web app to run under python3's “venv” module
* The web app source [code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) works, but you are going to need to adjust it so that sensitive data is not mixed with your source code and that the application runs over tls (self signed is just fine).  See the demo for specific guidance.

* 1.Install necessary packages:
* In the terminal in codespaces and enter the following commands
```
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
sudo apt install python3.10-venv
```
  * Use pip to install python package virtualenv
```
sudo pip3 install virtualenvwrapper
```
* 2. Customize the Flask app
  * Mkdir oauthlab and cd to that directory
    * In terminal enter the following commands
```
mkdir oauthlab
cd oauthlab
```
* in the explorer, an oauthlab folder will be created, drag that to your sec440 folder

  * Create a creds.json file and copy the code below inside
    * create the creds file in the oauthlab folder
![image](https://user-images.githubusercontent.com/60114072/228284264-5f18bee8-23ca-40a0-85e1-7e73746cc25b.png)
```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```
    * Replace potato with the client id from the oauth Test app
    * Replace carrot with the client secret generated from the oauth Test app

  * Create your webapp.py file, create the creds file in the oauthlab folder
    * Copy [Flask Web App Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) to a file called webapp.py
    * Some customizations:
      * Have it “import json”
      * Have it read in creds.json
```
fileObject = open("creds.json", "r")
jsoncontent = fileObject.read()
creds = json.loads(jsoncontent) 
```
      * Change variables to use values from json file. E.g:
```
client_id = creds['client_id']
client_secret = creds['client_secret"]
```
      * Change last block to use SSL
```
if __name__ == "__main__":
    # This allows us to use a plain HTTP callback
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"

    app.secret_key = os.urandom(24)
    # app.run(debug=True)
    app.run(ssl_context="adhoc")
```

* 3. Create and use virtual environment
* Enter the following commands into the terminal
```
python3 -m venv venv
source venv/bin/activate
```
  * Install wheel using pip
```
pip3 install wheel
```
  * Install requirements
```
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oathlib
```
  * Run the app:
```
python3 webapp.py
```
  * Open local Firefox and browse to https://127.0.0.1:5000/
    * Should see the JSON content of the users github profile!
