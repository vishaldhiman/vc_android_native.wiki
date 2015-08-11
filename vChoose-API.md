# vChoose API Documentation

* You can use Postman Chrome plugin to test these API calls.

[Main API Documentation](http://docs.vchoose.apiary.io/#reference)

## API Calls

### Search
http://vchoose.us/api/v1/public/search.json?search_locations=Highland%20park%20pittsburgh&search_tags=Italian&radius=1&search_priority=relevance

Type: GET

params:
* search_locations (required)
* search_tags (>= 3 chars)
* radius (required) - radius of search
* search_priority (optional) - relevance (default)/ avg_rating/price_asc/price_desc/rating_price

### Get Restaurant Info
http://vchoose.us/api/v1/public/restaurants/1167/details

Type: GET

params:
* 1167 in the above example is the restaurant_id which you know from the search results
* authentication-token is optional - but do pass it so that we can provide the vRecommends section

Note: if

### Signup via email
http://vchoose.us/users.json

Type: POST

params:
* user[email]
* user[password]
* user[username]

Note: though not required, for simplicity, lets keep username & email same
Response: error message, or success. On success, save the "authentication-token": "mVxun2LxV-3_VziMn58A". This token is the same as if the user is logged in

### Login via email
https://vchoose.us/users/sign_in.json

Type: POST

params:
* email
* password

Response: error message, or success. Save the userid that is returned. userid can be used for getting user profile. On success, save the "auth_token": "mVxun2LxV-3_VziMn58A". Include this and name it as 'authentication-token' in the header for all subsequent calls

### Get User Info
http://vchoose.us/api/v1/public/user/6/details

Type: GET

Response: gets user info such as user preferences, user favorites, and user ratings.

Note: authentication-token is required

### Autocomplete search
http://vchoose.us/api/v1/public/autocomplete?term=bu&count=5

Type: GET

Notes:
* Login authentication-token not required. Though you should pass it so that we can save what users are searching for what - much like google.
* count is just a hint to the max number is suggestions requested. That is, even if request 5, you may only get 3 results is that is all that is found but it will never exceed 5. Therefore, length(results) <= count

### Autocomplete tag
http://vchoose.us/api/v1/public/tag/autocomplete?term=v

Type: GET

Notes:
* Login authentication-token not required. Though you should pass it so that we can save what users are searching for what - much like google.

### Submit Ratings & Reviews
http://vchoose.us/api/v1/public/menu_items/2972/rate/5?format=json

Type: POST

Params:
* rating[rateable_type] = 'MenuItem'
* rating[review] = 'Some awesome review text'  (optional)

Notes:
* authentication-token is required
* The parameter rating[rateable_type] can be changed in future to allow ratings for other objects - for now only MenuItem is supported
* In the example shown above, the menu_item_id is 2972 (which is part of search results). The rating is 5

### Add Tag
http://vchoose.us/tag_assignments.json

Type: POST

Params:
* tag_name = 'Vegan' or any other tag name selected by user
* taggable_type = 'MenuItem'  (for now only menuitem is supported)
* taggable_id = menu_item_id   (number ID for the dish)

Notes:
* authentication-token is optional in the header, but please pass it so that we can save it for the user.

### Spellcheck
http://vchoose.us/api/v1/public/spellcheck?q=vegar&count=5

Type: GET

Params:
* q = 'Vegar' check spelling of this term
* count = 5  (max number of responses requested)

Notes:
* Use this to provide google like 'Did you mean' functionality
* The way it works is
** First do spellcheck and see if there are suggestions for corrected spelling (for ex, vegar probably means vegan)
** If no spellcheck resuls are found, this does more popular term search. (For ex, for 'fried race', this will suggest 'fried rice')

### Upload Image
http://localhost:3002/restaurants/india-garden-199c2f32-f286-44a2-a563-bc30c6876b6f/menu_items/16130

Type: PUT   (PUT is just like POST but is used for update)

Params:
* remotipart_submitted = true
* restaurant_id = 'india-garden-199c2f32-f286-44a2-a563-bc30c6876b6f'  (This is also part of the URL)
* id = 16130   (This is the menu item id)
* menu_item[assets_attributes[0[file]]] = <<actual_file_as_multipart>> 

Notes:
* Note that though on the website we are only allowing 1 image per dish, the index 0 in the file means that the system can allow multiple files using index 0,1,... - the client needs to take care which index to update. However, the search API only returns 1 image in the thumbnail key.
** Only 1 thumbnail per dish really speeds up the results.
* We can build a menu_item API call that can return all the ratings & images for a dish.