## Create Oauth Test App In Github
* Under Settings->Developer Settings, Create an OAuth Application in Github which will generate
* A client ID (this is public)
* A client Secret (guard this like a private key)
    * May need to create a new one
* You will need to specify the Home Page and Callback URL of your application similar to the screenshot below

## Creating the Flask Web App
* The source code for Flask can be found here, https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example
* Run the following commands to install all the necessary packages:
```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.10-venv
pip3 install virtualenvwrapper
```
* Copy the source code for the flask app into a file called webapp.py
* Make a creds.json file in the same directory as the flask webapp with the following contents
```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```
* Make sure to replace the Client_ID and client_secret
* Modify the webapp.py to read creds.json by changing the following and adding the following
```
fileObject = open("creds.json", "r")
jsoncontent = fileObject.read()
creds = json.loads(jsoncontent) 

\\ Change variables to use values from json file. E.g:

client_id = creds['client_id']

\\ Change last block to use SSL

if __name__ == "__main__":
    # This allows us to use a plain HTTP callback
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"
    app.secret_key = os.urandom(24)
    # app.run(debug=True)
    app.run(ssl_context="adhoc")
```
* Create the virtual environment and install dependencies with the following commands:
```
python3 -m venv venv
source venv/bin/activate
pip3 install wheel
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oauthlib
```
* Then run the following command to run the application:
```
python3 webapp.py
```
* Once this is done you should be able to browse to https://127.0.0.1:5000 and sign in with your GitHub credentials.

## Configuring Flask on EC2 instance
* The only difference in this instance is that you are changing the following line to look like this:
```
app.run(host=”0.0.0.0”, port=”5000”,ssl_context="adhoc")
```
* You may need to install other dependencies depending on the environment used but you will be told what it is you are missing if anything does not work. Also remember to run,
```
sudo apt-get update
```