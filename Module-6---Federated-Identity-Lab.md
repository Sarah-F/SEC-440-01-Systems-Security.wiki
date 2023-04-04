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
* Open xubuntu-lan, open a new terminal page and enter the following commands
```
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
sudo apt install python3.10-venv
```
  * Use pip to install python package virtualenv
```
pip3 install virtualenvwrapper
```
* 2. Customize the Flask app
  * Mkdir oauthlab and cd to that directory
    * In terminal enter the following commands
```
mkdir oauthlab
cd oauthlab
```
  * Create a creds.json file and copy the code below inside
    * In terminal enter the following commands
```
sudo nano creds.json
```
* Enter the follow code in the creds.json file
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

  * Create your webapp.py file
```
sudo nano webapp.py
```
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
pip3 install requests_oauthlib
```
  * Run the app:
```
python3 webapp.py
```
  * Open local Firefox and browse to https://127.0.0.1:5000/
    * Should see the JSON content of the users github profile!
![image](https://user-images.githubusercontent.com/60114072/228295161-ab4ee777-45a3-413e-a17d-7dd0c70d43b2.png)


## Step 3: Monitor the OAuth Process
* Using Firefox and the Web Developer/Network Tool, capture all the client requests to your application and Oauth Provider.  Refer to this for the Analysis deliverables below.

* Open firefox, and open tools, web developer tools redo, select network, select the settings wheel and select persist logs, then go back to terminal and rerun the ```python3 webapp.py``` command, open the ```https://127.0.0.1:5000``` link


* This is what happens when you first log in

![image](https://user-images.githubusercontent.com/60114072/228310370-5404a14a-4064-40ff-846e-97ea42323a1f.png)

### Analysis (DO DELIVERABLE 2 FIRST)
* Deliverable 1.  Find the initial communication with your application running on https://127.0.0.1:5000/.  Note the redirect to github.com.  Provide a screenshot similar to the one below that shows the first communication with github.

![image](https://user-images.githubusercontent.com/60114072/228304220-e2869be5-4380-4572-a33d-eeb9c0dd2ba3.png)

* Deliverable 2.  Provide a screenshot showing a preview of the response from the first successful request (Code 200) to github similar to the one below.

![image](https://user-images.githubusercontent.com/60114072/228303981-7187df4a-3f29-4c76-9b73-0a9c6a9f6b44.png)

* Deliverable 3. Find the following Post Request and examine the Request parameters.  What did you find? (No screenshots please)
  * I found my plaintext password, this is super bad.

* Log in and find the post request below

![image](https://user-images.githubusercontent.com/60114072/228305174-f02e1125-b72b-4337-a712-65f65150dadc.png) 

* Look at the request and document your findings.

* Deliverable 4.  Hunt down the response to:

[https://github.com/login/oauth/authorize?client_id=YOURCLIENTID&response_type=code&state=YOURSTAT](https://github.com/login/oauth/authorize?client_id=b25afc5e15409aa4c446&response_type=code&state=CzKIUeOT9isuRVOxUSOHvnbCBqVVKA)E.  Take a screenshot of the authorization code similar to the one below

![image](https://user-images.githubusercontent.com/60114072/228306553-dd8b53a6-ea84-4368-a7eb-0bc3a7da6ea1.png)

* Click on the authorize message found earlier and look at the headers

![image](https://user-images.githubusercontent.com/60114072/228306470-40f9670b-0523-4b62-8f6c-dabac41de6ee.png)

* Deliverable 5.  Find the successful GET to the github profile and display a preview that shows your github name

![image](https://user-images.githubusercontent.com/60114072/228310566-6a878c87-5188-4354-9f56-4a207796a319.png)

* Deliverable 6.  Upload your application to git, make sure your credentials are not uploaded.  Provide a screenshot that shows your src directory and a listing of your .gitignore file similar to the one below 
  * To do this enter the following commands in an xubuntu-lan terminal
```
pip3 freeze > requirements.txt
```
  * Upload your webapp.py and requirements file to github
![image](https://user-images.githubusercontent.com/60114072/229843275-1fb2a932-8c13-4c1d-a34a-4d68d48f8430.png)

## Step 4: Create OAuth “Prod App” for AWS EC2 Instance
### Create a new Ubuntu 22.04 LTS instance on AWS using the AWS Academy Learner Lab.  Create or edit the associated EC2 Security group such that tcp/5000 is allowed through
![image](https://user-images.githubusercontent.com/60114072/229830787-a1f17503-d9ff-4945-a9d0-3dd2e1dd26b8.png)
![image](https://user-images.githubusercontent.com/60114072/229831591-ffc68309-fb34-430a-ae65-8ccae00b7a79.png)

### Repeat Step 1 to create a new Github OAuth App called Prod to use on your EC2 server. Make note of the new Client ID and Secret
#### OAuth Settings in Github
* Under Settings->Developer Settings,-> OAuth Application, click register a new applicatiobn, create an OAUTH application in Github which will generate
  * A client ID (this is public)
  * A client Secret (guard this like a private key)
  * You will need to specify the Home Page and Callback URL of your application similar to the screenshot below
![image](https://user-images.githubusercontent.com/60114072/229851012-388031e1-0020-461d-97c4-ae231d12f1fe.png)

* After you create the Prod app, select create a client secret

## Step 5: Port and Configure your Webapp to EC2
* To connect to your instance, click on your instance id, click connect, and click connect again
![image](https://user-images.githubusercontent.com/60114072/229842200-fbc9656b-5759-45e8-b1bf-9038cf7fb397.png)

* You should land here
![image](https://user-images.githubusercontent.com/60114072/229842276-014aa220-20a8-40bb-9f34-d0ff09d8c785.png)

* To port the webapp do a wget from the webapp.py file you created
```
wget https://raw.githubusercontent.com/Sarah-F/SEC-440-01-Systems-Security/main/oauthlab/webapp.py
```
![image](https://user-images.githubusercontent.com/60114072/229842476-867be974-ff8a-4168-a859-67d8f3eb0e35.png)

* Edit the webapp.py file, change the last line to match the image below, add ```host='0.0.0.0', port=500, ``` in between the parenthesis before ssl_context
![image](https://user-images.githubusercontent.com/60114072/229848225-2a1ae1b1-7fbb-488a-a2b9-e149cc12cddf.png)

* Wget the reuirements.txt file and execute the following commands
```
wget https://raw.githubusercontent.com/Sarah-F/SEC-440-01-Systems-Security/main/oauthlab/requirements.txt
pip install -r requirements.txt
~you will need to do a sudo apt-get update and a sudo apt install python3-pip
```

* Create a new creds file, make it the same as last time using your new client id and client secret

* Rerun the following commands
* Create and use virtual environment
  * Enter the following commands into the terminal
```
pip3 install Flask
pip3 install requests_oauthlib
python3 webapp.py
```

* Go to the public Ip of your server
![image](https://user-images.githubusercontent.com/60114072/229851405-d407cb4c-92bf-4020-adb4-83631b2a1604.png)
![image](https://user-images.githubusercontent.com/60114072/229849159-df04b115-3db9-4322-ab74-043070145404.png)
![image](https://user-images.githubusercontent.com/60114072/229851347-39e5c720-b6be-4c91-b11f-916c6f03e67a.png)
![image](https://user-images.githubusercontent.com/60114072/229852175-bb10e460-be3b-4926-a73d-29a46684e45b.png)


## Reflection
* I thought the integration of flask on ubuntu was interesting. It was cool how easy the set up for federated identity with OAuth was, it took only a few minutes. I faced minimal problems throughout the lab and most of my issues were just typos. 