Welcome to the twilio_sms_email_bridge wiki!

This repo will cover the conversion of https://www.twilio.com/blog/build-sms-email-bridge-python-fastapi-twilio to step-by-step instructions.

sign-up for and obtain sendgrid api key

$ mkdir twilio-email-sms

$ cd twilio-email-sms

$ virtualenv env

$ source env/bin/activate

(env) $ pip install fastapi uvicorn pyngrok python-multipart python-dotenv twilio sendgrid

(env) $ touch .env

(env) $ FROM_EMAIL='YourEmailAddress'" > .env

(env) $ echo "export TO_EMAIL='YourEmailAddress'" >> .env

(env) $ echo "export SENDGRID_API_KEY='YourSendGridAPIKey'" >> .env

(env) $ echo "export TWILIO_SMS_FROM='+1YourTwilioPhoneNumber'" >> .env

(env) $ cat .env

(env) $ source .env

(env) $ pip install -U Authlib httpx

(env) $ uvicorn main:app --reload

Second terminal

Terminal $ brew cask install ngrok

Terminal $ ngrok http 8000

use https: address for Twilio Console Phone number messaging web-hook

Return to original terminal for launch of:

(env) $ uvicorn main:app --reload

visit http://127.0.0.1:8000

Issue

127.0.0.1 refused to connect.
Try:

Checking the connection
Checking the proxy and the firewall
ERR_CONNECTION_REFUSED


ATHUL CYRIAC AJAY

Email :  athul8720@gmail.com
GitHub: athul
Twitter:  athulcajay

https://github.com/athul/SMS-Email-Bridge

