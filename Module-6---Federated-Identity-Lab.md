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
* Under Settings->Developer Settings, Create an OAuth Application in Github which will generate
  * A client ID (this is public)
  * A client Secret (guard this like a private key)
  * You will need to specify the Home Page and Callback URL of your application similar to the screenshot below


