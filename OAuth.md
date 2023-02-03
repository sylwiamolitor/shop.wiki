Used open-source django-allauth https://django-allauth.readthedocs.io/en/latest/installation.html 

To Google authentication to work, admin has to create site (url http://127.0.0.1:8000/admin/sites/site/2/change/):

Parameters: 

Domain name: http://127.0.0.1:8000/google

Display name: http://127.0.0.1:8000/google

and create social application (url: http://127.0.0.1:8000/admin/socialaccount/socialapp/add/):

Parameters: 

Provider: Google

Name: OAuth App


![obraz](https://user-images.githubusercontent.com/43808701/216716050-d45100d7-ee1f-4315-a094-803c00b76b91.png)


Client id: *insert client id from Google*

Secret key: *insert secret key from Google*

and also add "http://127.0.0.1:8000/google" to Sites.


Client id and secret key can be generated on Google Cloud. On Google Cloud urls must be definied:  http://127.0.0.1 as JavaScript source and  http://127.0.0.1:8000/accounts/google/login/callback/ as Authorized redirect URIs.