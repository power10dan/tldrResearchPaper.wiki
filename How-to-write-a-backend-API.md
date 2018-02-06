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
(defn _get-all-children
  "given n many nodes find all the children of each node in a set union"
  [& ts]
  (let [q0 (format "WITH [%s] as ts %n" (apply str (interpose "," ts)))
        q1 "MATCH (p:Original)-[:cites]->(c:Cited) \n"
        q2 "WHERE p.title in ts OR ID(p) in ts RETURN DISTINCT c \n"]
    (map massage-node
         (-> (cy/query *neo4j_db* (apply str q0 q1 q2))
             (get-in [:data])
             flatten))))


(defn get-all-children
  "Wrapper around the engine _get-all-children this function checks the results of
  the service api, if good returns a 2-tuple (true, results) if bad return false
  an error message"
  [& ts]
  (let [res (apply _get-all-children ts)]
    (if (not (empty? res))
      [true res]
      [false "No papers found"])))
```

You'll notice two functions. The real engine is `_get-all-children` this function is making the call to neo4j and is setup to take any number `id`s or `title`s in a list (hence the `& ts` argument, see [here](http://clojure-doc.org/articles/language/functions.html#variadic-functions)). The function that does the actually work should always take a variable number of arguments as long as it makes sense. Once you perform the query with `(cy/tquery)` or `(cy/query)` the need to `map massage-node your-result` because `massage-node` extracts the useful information from the `neo4j` response. You'll notice that I need to use `apply str ...` `apply` basically applies the given function to its input list, see [here](https://clojuredocs.org/clojure.core/apply) for examples. We need to do this because we are using multi-variadic functions (the `[& ts]`) which wraps the arguments into a list implicitly. Basically I follow this process:
1. Find the query you need to write your core logic function
2. Test that query out in the neo4j dashboard
3. Write the actual work function by passing the strings you need to (cy/tquery ...) (cy/query...) You will always need to include `*neo4j_db*` which holds the connection details
4. Then you write the wrapper around it which will be extremely similar to the one shown here.

The wrapper you write should be an almost exact copy of the one you see here. The wrapper function should **always return a 2-tuple of [bool result]** to the handler. Which leads me to handers...

### Handlers
A handlers purpose is to __separate the http request from the data__. So you get an http request, the handler extracts the relevant data, and then passes the data to your core function. **The interface you choose is super important** because everything downstream will expect data a certain way. For example the handler for `get-all-shared-children` looks like this:

```clojure
(defn get-all-children
  "Given a request that specifies a n-many paper titles get all children for each
  paper with no duplicates"
  [req]
  (let [[ok? res] (apply neo/get-all-children (massage-req req))]
    (if ok?
      {:status 200
       :headers {"Content-Type" "application/json"}
       :body res}
      (http/bad-request res))))
```

where `massage-req` looks like this:
```clojure
(defn massage-req
  "Given a request pull out titles and ids and process them returns a collection
  of valid titles and ids"
  [req]
  (let [_ts (get-in req [:query-params "title"])
        _is (get-in req [:query-params "id"])
        ts (cond (coll? _ts) _ts (not-nil? _ts) (vector _ts) :else nil)
        is (cond (coll? _is) _is (not-nil? _is) (vector _is) :else nil)]
    (distinct (concat
               (when ts
                 (map #(format "'%s'" (str/replace % "\"" "")) ts))
               (when is
                 (map parse-int is))))))

```
The interface I've defined here is any number of `id`'s or `title`'s. But these come out of the request as strings so I need to pre-process them before I pass them to my core logic. These things should happen in the handler function **not in the core functions**. The reason for this is that these interfaces may change a bunch but because your core logic should be as abstracted as possible it shouldn't change much at all. This also allows for easier debugging. So `massage-req` grabs two lists out of the request and processes them. For `title`'s I remove any escaped strings because my core logic assumes a plain string, for `id`'s I parse them to integers. Now you can see why you must return a 2-tuple from the core logic wrapper, its so that the handler can easily dispatch your result and return a response. If you are adding any logic that touches neo4j then **assume the user will be sending one or many** start nodes and please **follow the interface I've already designed here**.

### Adding your api to home.clj
Now that you have your handler made and your core logic function and it's wrapper you can add your api to the `defoutes` call in `tldr_be/src/clj/tldr_be/routes/home.clj` as I described above. You can also check the specific luminus docs for [routes](http://www.luminusweb.net/docs/routes.md) for details. After this you restart your server and test it out with postman.
