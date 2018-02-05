## Overview
All api's are supported in `tldr_be/src/clj/tldr_be/routes/home.clj` and are defined using the `defroutes` macro. Here is the snapshot as of Jan 30, 2018:
```clojure
(defroutes bus-routes ;;business-routes
  (POST "/api/uploadFile/"       [] d/insert-doc!)
  (GET  "/api/getFile/"          [] d/get-doc)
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
#### Upload a pdf to the server for processing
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
#### Given a filename or post gres id return the pdf of a file if one exists.
**API:** /api/getFile/     
**Request:** Query Parameters 
```
http://localhost:3000/api/getFile/?pgid=5&filename="bananas_lenses"
http://localhost:3000/api/getFile/?pgid=5
http://localhost:3000/api/getFile/?filename="bananas_lenses"
```

**Request:** NodeJS Request Style    
```javascript 
var request = require("request");

var options = { method: 'GET',
  url: 'http://localhost:3000/api/getFile/',
  qs: { pgid: '5', filename: '%22bananas_lenses%22' },
  headers: 
   { 'Postman-Token': '999ca26e-5591-0b5d-cad9-8d61a0d932b3',
     'Cache-Control': 'no-cache' } };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```
### Get Children Union
#### Given one or many neo4j ids or titles return all the children that are reachable from the start nodes in one edge.   
**API:** /api/getChildrenUnion/   
**Request:** Query Parameters
```
http://localhost:3000/api/getChildrenUnion/?title="Variational Databases"&id=1140&title="Formula Choice Calculus"
http://localhost:3000/api/getChildrenUnion/?title="Variational Databases"&title="Formula Choice Calculus"
http://localhost:3000/api/getChildrenUnion/?title="Variational Databases"
http://localhost:3000/api/getChildrenUnion/?id=1140
http://localhost:3000/api/getChildrenUnion/?id=1023&id=1140&id=1143
```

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
#### Same as get Children Union but with an intersection      
**API:** /api/getChildrenInter/   
**Request:** Query Parameters
```
http://localhost:3000/api/getChildrenInter/?title="Variational Databases"&id=1140&title="Formula Choice Calculus"
http://localhost:3000/api/getChildrenInter/?title="Variational Databases"&title="Formula Choice Calculus"
http://localhost:3000/api/getChildrenInter/?title="Variational Databases"
http://localhost:3000/api/getChildrenInter/?id=1140
http://localhost:3000/api/getChildrenInter/?id=1023&id=1140&id=1143
```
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
