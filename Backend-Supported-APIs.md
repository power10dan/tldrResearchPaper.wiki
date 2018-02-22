## Overview
All api's are supported in `tldr_be/src/clj/tldr_be/routes/home.clj` and are defined using the `defroutes` macro. Here is the snapshot as of Feb 20, 2018:
```clojure
(defroutes bus-routes ;;business-routes
  (POST "/api/uploadFile/"       [] d/insert-doc!)
  (GET "/api/getFile/"           [] d/get-doc)
  (GET "/api/searchByTerm/"       [] d/search-postgres)
  (GET  "/api/getChildrenUnion/" [] neo/get-all-children)
  (GET  "/api/getChildrenInter/" [] neo/get-all-shared-children)
  (GET  "/api/getChildrenUnionBy/" [] neo/get-all-children-by)
  (GET  "/api/getChildrenInterBy/" [] neo/get-all-shared-children-by)
  (GET  "/api/getNumNodes/"      [] neo/get-nodes)
  (GET "/api/getSubGraph/"       [] neo/get-subgraph)
  (GET "/api/getRecChildren/"       [] neo/get-recommended-children)
  (GET "/api/getRec/"       [] neo/get-recommended)
  (POST "/login/" [] auth_handler/create-auth-token)
  (GET "/get-user" [] (restrict auth_handler/get-user {:handler auth/is-auth?
                                                       :on-error on-error})))
```
You'll notice that `get-user` has extra logic. This route (or view if you are used to Django) is restricted for authorized user's only and only serves as an example of how to do this. It does nothing interesting.


## Text Based Examples
### UploadFile
#### Upload a pdf to the server for processing
**API:** /api/uploadFile/  
**Request:** NodeJS style
```javascript
var form = new FormData();
form.append("file", "/home/doyougnu/Downloads/bananas_lenses.pdf");

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://secret-inlet-27367.herokuapp.com/api/uploadFile/",
  "method": "POST",
  "headers": {
    "Cache-Control": "no-cache",
    "Postman-Token": "9d3d9d0c-65c4-4332-18cb-4935319005e5"
  },
  "processData": false,
  "contentType": false,
  "mimeType": "multipart/form-data",
  "data": form
}

$.ajax(settings).done(function (response) {
  console.log(response);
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

### getNumNodes    
**API:** /api/getNumNodes/   
**Request:** Query Parameters
```
http://localhost:3000/api/getNumNodes/?numNodes=-10
http://localhost:3000/api/getNumNodes/?numNodes=10
http://localhost:3000/api/getNumNodes/?numNodes=0
http://localhost:3000/api/getNumNodes/?numNodes="aaaa"
```
**Results:** in order    
```
-10: [
    {
        "forename": [
            "Parisa",
            "Arash",
            "Eric"
        ],...
10: [
    {
        "forename": [
            "Parisa",
            "Arash",
            "Eric"
        ],...

0: Malformed request! Check for mischievous gnomes!
"aaa": Malformed request! Check for mischievous gnomes!
```
**Request:** NodeJS style   

```javascript
var fs = require("fs");
var request = require("request");

var options = { method: 'GET',
  url: 'http://localhost:3000/api/getNumNodes/',
  qs: { numNodes: '%22aaa%22' },
  headers: 
   { 'Postman-Token': 'fef181a5-5c0b-a936-5359-2ec890c6fa81',
     'Cache-Control': 'no-cache',
     'content-type': 'multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' },
  formData: 
   { file: 
      { value: 'fs.createReadStream("/home/doyougnu/Downloads/sle11-semantics-first.pdf")',
        options: 
         { filename: '/home/doyougnu/Downloads/sle11-semantics-first.pdf',
           contentType: null } } } };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```
### getChildrenUnionBy    
**API:** /api/getChildrenUnionBy/   
**Request:** Query Parameters
```
http://localhost:3000/api/getChildrenUnionBy/?title="Variational Databases"&id=3857
http://localhost:3000/api/getChildrenUnionBy/?title="Variational Databases"&id=3857&surname="Chen"
```
**Results:** in order    
```
No Chen: "No Papers Found"
Chen: [
    {
        "forename": [
            "M",
            "E",
            "S"
        ],
        "surname": [
            "Erwig",
            "Walkingshaw",
            "Chen"
        ],
        "title": [
            "An Abstract Representation of Variational Graphs"
        ], ...
```
**Request:** NodeJS style   

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'http://localhost:3000/api/getChildrenUnionBy/',
  qs: 
   { title: '%22Variational%20Databases%22',
     id: '3857',
     surname: '%22Chen%22' },
  headers: 
   { 'Postman-Token': '3e890aeb-567a-a430-6faa-e5299fa8bb17',
     'Cache-Control': 'no-cache',
     mode: 'cors',
     'Content-Type': 'application/json',
     'content-type': 'multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' },
  formData: 
   { 'titles[0]': 'another paper',
     'titles[1]': 'Propositions as Types *' } };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});
```
### getSubGraph   
**API:** /api/getSubGraph/   
**Request:** Query Parameters
```
http://localhost:9678/api/getSubGraph/?id=3
http://localhost:9678/api/getSubGraph/?id=2&n=2&id=1
```
**Results:** in order    
```
[
    {
        "volume": [
            "8"
        ],
        "forename": [
            "Q",
            "J",
            "M",
            "D"
        ],
        "surname": [
            "Zeng",
            "Patel",
            "Page"
...
```

```
[
    {
        "forename": [
            "S",
            "M",
            "E"
        ],
        "surname": [
            "Chen",
            "Erwig",
            "Walkingshaw"
        ],
        "title": [
...
```
**Request:** NodeJS style   

```javascript
var form = new FormData();
form.append("file", "");

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:9678/api/getSubGraph/?id=3",
  "method": "GET",
  "headers": {
    "Content-Type": "application/json",
    "mode": "cors",
    "Cache-Control": "no-cache",
    "Postman-Token": "55f74e05-384e-9076-b0bf-5473ca8cf9a1"
  },
  "processData": false,
  "contentType": false,
  "mimeType": "multipart/form-data",
  "data": form
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
As you noticed in the second example passing an `n` will give you a subgraph `n` nodes away from the nodes you've given the api.    

**CAREFUL WITH THIS API** in its current implementation this api is slow because we need to translate it into an `apoc` procedure. Typical response times are <10 seconds but >5 seconds. You also could get **way more data** than you expect if you aren't careful, passing large n's will scale your data a ton!

### getRecChildren   
**API:** /api/getRecChildren/   
**Request:** Query Parameters
**Description**: Given a bunch of nodes as titles or id's get the highest impact, recommended children, in decreasing order of influence (so the first child is most influential) for all the given nodes.
```
http://localhost:9678/api/getRecChildren/?id=3&id=5&title="Formula choice calculus
http://localhost:9678/api/getRecChildren/?id=3
```
Results in order:   
```
[
    {
        "forename": [
            "M",
            "E"
        ],
        "surname": [
            "Erwig",
            "Walkingshaw"
        ],
        "title": [
            "The Choice Calculus: A Representation for Software Variation"
        ],
        "id": 835,
```

```
[
    {
        "forename": [
            "B",
            "T",
            "V",
            "P",
            "G"
        ],
        "surname": [
            "Cate",
            "Dalmau",
            "Kolaitis"
        ],
        "title": [
            "Learning schema mappings"
```

Notice that if you just give it one node, as in the second example, then you'll get the complete list of children for that node with the most influential at the top. You can also give this api multiple `id` and `title` query params, whatever is easier.

**Request:** NodeJS style   

```javascript
var form = new FormData();
form.append("file", "");

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:9678/api/getRecChildren/?id=3",
  "method": "GET",
  "headers": {
    "Content-Type": "application/json",
    "mode": "cors",
    "Cache-Control": "no-cache",
    "Postman-Token": "36c74598-c962-92c5-bef3-1f80ae7f16fb"
  },
  "processData": false,
  "contentType": false,
  "mimeType": "multipart/form-data",
  "data": form
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

#### Performance
 this algorithm is actually really fast at the moment <500ms for my localhost with 21 original papers. Expect that to be longer in production especially because this will scale as the database grows.

### SearchByTerm
#### Given an author or title, return top 10 matches
**API:** /api/searchByTerm/     
**Request:** Query Parameters 
```
http://localhost:9678/api/searchByTerm/?search_query="Martin Erwig"
http://localhost:9678/api/searchByTerm/?search_query="nomatch"
```

**Request:** NodeJS Request Style    
```var request = require("request");

var options = { method: 'GET',
  url: 'http://127.0.0.1:9678/api/searchByTerm/',
  qs: { search_query: '%22Martin%20Erwig%22' },
  headers: 
   { 'Postman-Token': '20037ce1-395c-6e49-accd-63dbda4ec161',
     'Cache-Control': 'no-cache' } };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});

```
#### Sample output
```
[
    {
        "pgid": 3,
        "p_title": "GoalDebug: A Spreadsheet Debugger for End Users"
    },
    {
        "pgid": 1,
        "p_title": "Semantics-Based Explanations"
    }
]
```

### getRecChildren   
**API:** /api/getRec/   
**Request:** Query Parameters
#### Description
 Given the pgid or titles of nodes get the most influential nodes around within 1 leg around them

```
http://localhost:9678/api/getRec/?id=19&title="Variational databases"
http://localhost:9678/api/getRec/?id=23&id=9
http://localhost:9678/api/getRec/?title="Variational Databases"
```
Results in order:   
```
[
    {
        "forename": [
            "L",
            "T",
            "B"
        ],
        "surname": [
            "Augustsson",
            "Coquand",
            "Nordstrrm"
        ],
        "title": [
            "A short description of Another Logical Framework"
        ],
        "id": 828,
...
```

This one is query a node that has no grandparent and a node that doesn't exist. In this case we get the recommended children of the nodes that do exist
```
[
    {
        "forename": [
            "S",
            "A",
            "S",
            "A",
            "A"
        ],
        "surname": [
            "Bhattacherjee",
            "Chavan",
            "Huang",
            "Deshpande",
            "Parameswaran"
        ],
        "title": [
            "Principles of dataset versioning: Exploring the recreation/storage tradeoff"
        ],
        "id": 831,
        "labels": [
            "Cited"
        ]
    },
    {
        "forename": [
            "B",
            "V",
...
```

```
No papers found
```

**Request:** NodeJS style   

```javascript
var form = new FormData();
form.append("file", "");

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:9678/api/getRec/?id=23,9",
  "method": "GET",
  "headers": {
    "Content-Type": "application/json",
    "mode": "cors",
    "Cache-Control": "no-cache",
    "Postman-Token": "c20719b9-9477-4dec-5ccf-a3c0633cb501"
  },
  "processData": false,
  "contentType": false,
  "mimeType": "multipart/form-data",
  "data": form
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

#### Performance
 this api is pretty fast at the moment 200 < x <= 800ms. But expect that to scale with the db. That being said these times were with 22 papers and 1297 nodes.

### TroubleShooting
 Something happen with this api and not the union api? Are you sure you've installed the `apoc` plugin into neo4j? See [here](https://github.com/power10dan/tldrResearchPaper/wiki/Neo4j-installation-and-setup)