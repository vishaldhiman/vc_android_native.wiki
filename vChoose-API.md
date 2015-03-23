# vChoose API Documentation

[Main API Documentation](http://docs.vchoose.apiary.io/#reference)

## API Calls

### Signup via email
http://localhost:3002/users.json

Type: POST

params:
* user[email]
* user[password]
* user[username]

Note: though not required, for simplicity, lets keep username & email same
Response: error message, or success. On success, save the "authentication_token": "mVxun2LxV-3_VziMn58A". This token is the same as if the user is logged in

### Login via email
http://localhost:3002/users/sign_in.json

Type: POST

params:
* email
* password

Response: error message, or success. On success, save the "authentication_token": "mVxun2LxV-3_VziMn58A". Include this authentication_token in the header for all subsequent calls
