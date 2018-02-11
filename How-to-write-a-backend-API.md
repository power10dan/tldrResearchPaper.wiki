### Objective
The objective of this document is to familiarize a developer with the process of adding an api to the backend. This document includes what blocks of code do what, the pattern that all api's follow and how to test your brand new api.

### Overview
The most important file you'll need to be aware of is the `home.clj` file located at `tldr_be/src/clj/tldr_be/routes/`. The relevant bit looks like this:
```clojure
(defroutes bus-routes ;;business-routes
  (POST "/api/uploadFile/"       [] d/insert-doc!)
  (GET "/api/getFile/"           [] d/get-doc)
  (GET  "/api/getChildrenUnion/" [] neo/get-all-children)
  (GET  "/api/getChildrenInter/" [] neo/get-all-shared-children)
  (GET "/api/testing/" [] (http/ok "Hi there!"))
  ;; (POST "/api/addSummary/"    [] sum_handler/insert-sum)
  ;; (POST "/api/sumUpVote/"     [] sum_handler/up-vote-sum)
  ;; (POST "/api/sumDownVote/"   [] sum_handler/down-vote-sum)
  (POST "/login/" [] auth_handler/create-auth-token)
  (GET "/get-user" [] (restrict auth_handler/get-user {:handler auth/is-auth?
                                                       :on-error on-error})))
```
This is using the `defroutes` macro from the [compojure](https://github.com/weavejester/compojure) library. Clojure doesn't have a "web framework" like django or rails, in fact the community detests such things. Instead the "framework" we are using [luminus](http://www.luminusweb.net/) is a set of sane defaults rather than a batteries-included monolith. Generally if you run into trouble you check the [luminus docs](http://www.luminusweb.net/docs) first, if you can't get help there then you check out the library documentation.

For our purposes you will just add the request to this macro like so:
```clojure
(MY-REQUEST-TYPE "api/my-new-api/" [] my-handler-namespace/my-handler
```
Where `MY-REQUEST-TYPE` is an http type like GET, POST etc. these are defined in compojure. The general pattern is this:    
 1. You write you api logic either in a separate folder or namespace if it is a distinct feature
    * Example: `tldr_be/src/clj/tldr_be/doc` should hold all the functions and services related to documents
 2. Then you write the handler that wraps around your logic and put that in `your-api-logic/handler.clj` file
    * Example: `tldr_be/src/clj/tldr_be/doc/handler.clj` defines the `handler` for the core doc functions
    * I'll get to the specifics of what handlers are later for now just know that they separate the http request from the core logic of your api or feature
 3. Then you add the route the `defroutes` in the `routes/home.clj` file as above. This exposes your handler to the outside world via the api you've chosen.
 4. Restart your server (although this is unnecessary its nice to have a black namespace)
 5. Test your api out in postman
 6. Lastly, You add the api to the `Backend Supported API` documentation on this wiki. Using your test examples from postman.

Now lets go through this process step by step...

### Core logic
As an example I'll show you how I made the `getChildrenUnion` api. This api needs to interface with neo4j. Whenever I need to interface with neo4j I look up the query I'm looking for on the internet. Then I turn this into clojure code. The core logic for this api sits in `tldr_be/src/clj/tldr_be/neo4j/core.clj` and the function looks like this:

```clojure
(defn get-all-children
  "given n many nodes find all the children of each node in a set union"
  [& ts]
  (let [q0 (format "WITH [%s] as ts %n" (apply str (interpose "," ts)))
        q1 (format "MATCH (p:%s)-[]->(c:%s) \n" @parent-label @child-label)
        q2 "WHERE p.title in ts OR ID(p) in ts RETURN DISTINCT c \n"]
    (query-neo4j q0 q1 q2)))
```

For neo4j queries, I've defined and written the entire neo4j module to have an interface of a string that represents the cypher query. Then I've defined the function `query-neo4j` to actually perform the query. So you need to define your query and then pass all the arguments *as strings* to the `query-neo4j` function, which can take any number of arguments. The reason for this is that we have DRYer code and that makes it easier to extend the existing module with new functions. `query-neo4j` calls massage-nodes which filters out all the neo4j specific data, if you need to return different data than other apis you'll have to write a special case. The next thing you'll need to understand is the core-wrapper that wraps around the core logic and returns a 2-tuple to the actual handler in the `handler` file. This is done by passing in your core function to a higher ordered function I've defined:
```clj
(defn core-wrapper
  "Given a function that performs a neo4j query. Wrap the function nice and pretty
  for the handler"
  [f & ts]
  (let [res (apply f ts)]
    (if (not (empty? res))
      [true res]
      [false "No papers found"])))
```

The handler for your core function is created by passing the core function to the `core-wrapper`. Because basically every api will need to run a core function and then return a 2-tuple to the handler we can factor out those operations into the `core-wrapper` and just pass in the core function as `f` and the core functions arguments as `& ts`. see [here](http://clojure-doc.org/articles/language/functions.html#variadic-functions) for information on that syntax. 


Some other notes: The function that does the actually work should always take a variable number of arguments as long as it makes sense. You'll notice that I need to use `apply str ...` `apply` basically applies the given function to its input list, see [here](https://clojuredocs.org/clojure.core/apply) for examples. We need to do this because we are using multi-variadic functions (the `[& ts]`) which wraps the arguments into a list implicitly. Basically I follow this process:
1. Find the query you need to write your core logic function
2. Test that query out in the neo4j dashboard
3. Write the actual work function by passing the strings you need to `query-neo4j`, which will automatically call `massage-nodes`
4. Then you write the wrapper around it which will be extremely similar to the one shown here.

The wrapper function should **always return a 2-tuple of [bool result]** to the handler. Which leads me to handlers...

### Handlers
A handlers purpose is to __separate the http request from the data__. So you get an http request, the handler extracts the relevant data, and then passes the data to your core function. **The interface you choose is super important** because everything downstream will expect data a certain way. For example the handler for `get-all-shared-children` and for everything in the neo4j module expects any number of `id`'s or `title`'s and `surname`'s. So In the `utils.core.clj` file I define helper functions `massage-req` and `response-wrapper`. They look like this:

```clojure
(defn massage-req
  "Given a request pull out titles and ids and process them returns a collection
  of valid titles and ids"
  [req]
  ;; TODO: Convert to middleware
  (let [to-vec (fn [a] (cond (coll? a) a (not-nil? a) (vector a) :else nil))
        massage-str (fn [a] (map #(format "'%s'" (str/replace % "\"" "")) a))
        ts (to-vec (get-in req [:query-params "title"]))
        is (to-vec (get-in req [:query-params "id"]))
        fs (to-vec (get-in req [:query-params "forename"]))
        ss (to-vec (get-in req [:query-params "surname"]))]
    (distinct (concat
               (when ts (massage-str ts))
               (when is (map parse-int is))
               (when fs (massage-str fs))
               (when ss (massage-str ss))))))
```

```clojure
(defn response-wrapper
  "Given a function and a function to feed the first one and request call the
  function and wrap the response appropriately"
  [req f g]
  (let [[ok? res] (apply f g (massage-req req))]
    (if ok?
      {:status 200
       :headers {"Content-Type" "application/json"}
       :body res}
      (http/bad-request res))))
```

The interface I've defined here is any number of `id`'s or `title`'s or `surname`'s. But these come out of the request as strings so I need to pre-process them before I pass them to my core logic. These things should happen in the handler function **not in the core functions**. The reason for this is that these interfaces may change a bunch but because your core logic should be as abstracted as possible it shouldn't change much at all. This also allows for easier debugging. So `massage-req` grabs the lists out of the request and processes them. For `title`'s and `surname`'s I remove any escaped strings because my core logic assumes a plain string, for `id`'s I parse them to integers. Now you can see why you must return a 2-tuple from the core logic wrapper, its so that the handler can easily dispatch your result and return a response. If you are adding any logic that touches neo4j then **assume the user will be sending one or many** start nodes and please **follow the interface I've already designed here**. The response wrapper takes two functions, the first should be the `core-wrapper` the second should be the actual core function. It then generates the function that will be called by an external source via the api by passing the core function to the `core-wrapper`. Here is what the `get-all-children handler looks like:

```clj
(defn get-all-children
  "Given a request that specifies a n-many paper titles get all children for each
  paper with no duplicates"
  [req]
  (response-wrapper req neo/core-wrapper neo/get-all-children))
```

We could hard code the call to the `core-wrapper` but I figured I would leave it as an input in case you need to do anything special. So to generate the handler function, I pass the `core-wrapper` which takes an `f` and `& ts` and returns a 2-tuple, and the core-function. So the handler will then be a function that takes `& ts` because of currying. When a request comes in the response wrapper will call the core-wrapper with the core function, and inspect the 2-tuple returned by the core-wrapper, then it will dispatch the request as appropriate. The reason for all these function calls is that each one has a separated concern which makes our cohesion very high and our coupling very low.

### Adding your api to home.clj
Now that you have your handler made and your core logic function and it's wrapper you can add your api to the `defoutes` call in `tldr_be/src/clj/tldr_be/routes/home.clj` as I described above. You can also check the specific luminus docs for [routes](http://www.luminusweb.net/docs/routes.md) for details. After this you restart your server and test it out with postman.
