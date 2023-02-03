Used open-source django-allauth https://django-allauth.readthedocs.io/en/latest/installation.html 

To Google authentication to work, admin has to create site (url http://127.0.0.1:8000/admin/sites/site/2/change/):

Parameters: 

Domain name: http://127.0.0.1:8000/google

Display name: http://127.0.0.1:8000/google

and create social application (url: http://127.0.0.1:8000/admin/socialaccount/socialapp/add/):

Parameters: 

Provider: Google

Name: OAuth App

Client id: *insert client id from Google*

Secret key: *insert secret key from Google*

and also add "http://127.0.0.1:8000/google" to Sites.


Client id and secret key can be generated on Google Cloud. On Google Cloud urls must be definied:  http://127.0.0.1 as JavaScript source and  http://127.0.0.1:8000/accounts/google/login/callback/ as Authorized redirect URIs.


![obraz](https://user-images.githubusercontent.com/43808701/216716458-541a1f26-8644-4b34-9860-e48e96f5f121.png)

![obraz](https://user-images.githubusercontent.com/43808701/216716491-06aef9b1-9ba1-4984-861e-0028f08ab836.png)

![obraz](https://user-images.githubusercontent.com/43808701/216716637-a626581b-25f7-4dd7-a93d-173c62fb9404.png)

