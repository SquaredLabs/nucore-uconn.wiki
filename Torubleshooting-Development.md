If the page fails with
```
Processing by FacilitiesController#index as HTML
Completed 500 Internal Server Error in 23ms (ActiveRecord: 0.0ms)



ArgumentError (dump format error (user class)):
```
this is a bug with the session cookies. When you have a session from a newer branch, it can cause this. Delete your cookies and retry.