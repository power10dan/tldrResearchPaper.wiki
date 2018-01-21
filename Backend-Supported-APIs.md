## Overview
All api's are supported in `tldr_be/src/clj/tldr_be/routes/home.clj` and are defined using the `defroutes` macro. Here is the snapshot as of Jan 20, 2018:
```clojure
(defroutes bus-routes ;;business-routes
  (POST "/api/uploadFile/"    [] d/insert-doc!)
  (POST "/api/getFileByName/" [] d/get-doc-by-filename)
  (POST "/api/addSummary/"    [] sum_handler/insert-sum)
  (POST "/api/sumUpVote/"     [] sum_handler/up-vote-sum)
  (POST "/api/sumDownVote/"   [] sum_handler/down-vote-sum)
  (POST "/login/" [] auth_handler/create-auth-token)
  (GET "/get-user" [] (restrict auth_handler/get-user {:handler auth/is-auth?
                                                       :on-error on-error})))
```
You'll notice that `get-user` has extra logic. This route (or view if you are used to Django) is restricted for authorized user's only and only serves as an example of how to do this. It does nothing interesting.

## TODO: Add postman examples to github project and link in this document.