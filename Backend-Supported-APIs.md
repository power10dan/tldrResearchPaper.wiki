## Overview
All api's are supported in `tldr_be/src/clj/tldr_be/routes/home.clj` and are defined using the `defroutes` macro. Here is the snapshot as of Jan 30, 2018:
```clojure
(defroutes bus-routes ;;business-routes
  (POST "/api/uploadFile/"       [] d/insert-doc!)
  (POST "/api/getFile/"          [] d/get-doc)
  (GET  "/api/getChildrenUnion/" [] neo/get-all-children)
  (GET  "/api/getChildrenInter/" [] neo/get-all-shared-children)
  (POST "/login/" [] auth_handler/create-auth-token)
  (GET "/get-user" [] (restrict auth_handler/get-user {:handler auth/is-auth?
                                                       :on-error on-error})))

```
You'll notice that `get-user` has extra logic. This route (or view if you are used to Django) is restricted for authorized user's only and only serves as an example of how to do this. It does nothing interesting.

## Postman Examples

-Download the file at the following link: https://drive.google.com/file/d/16xYszmIWEv1VRl9GnkttIAh5JuB9LhD_/view?usp=sharing

-Unzip the file, then import it through Postman.

## Text Based Examples
### UploadFile
**API:** /api/uploadFile/  
**Request:** NodeJS style
```javascript
var request = require("request");

var options = { method: 'POST',
  url: 'http://localhost:3000/api/uploadFile/',
  headers: 
   { mode: 'cors',
     'Content-Type': 'application/json',
   },
  formData: { file: undefined } };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```

### GetFile
**API:** /api/getFile/   
TODO after converting to a GET request   
**Request:** NodeJS style
```javascript
```
### Get Children Union
**API:** /api/getChildrenUnion/   
**Request:** NodeJS style   
```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'http://localhost:3000/api/getChildrenUnion/',
  qs: 
   { title: 
      [ '%22Formula%20Choice%20Calculus%22',
        '%22soem%20other%20paper%22' ],
     id: [ '0', '22' ] },
  headers: 
   { mode: 'cors',
     'Content-Type': 'application/json',
   },
  formData: {} };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```
**Note**: This will accept any number of `id` or `title` or just one of either, so you can mix `id` and `title` or not. Your choice


### get Children Intersection   
**API:** /api/getChildrenInter/   
**Request:** NodeJS style   

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'http://localhost:3000/api/getChildrenInter/',
  qs: 
   { id: [ '0', '22' ],
     title: '%22Semantics-Driven%20DSL%20Design%20%2A' },
  headers: 
   { 'Cache-Control': 'no-cache',
     mode: 'cors',
     'Content-Type': 'application/json',
   },
  formData: {} };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```
**Note**: This follows the exact same pattern as the union api, you can send one or many of `id` or `title` or both as shown. If you only send one then by definition of a set union you'll get all children for just that node

**Toubleshooting**: Something happen with this api and not the union api? Are you sure you've installed the `apoc` plugin into neo4j? See [here](https://github.com/power10dan/tldrResearchPaper/wiki/Neo4j-installation-and-setup)
