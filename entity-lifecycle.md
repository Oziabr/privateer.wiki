### basic html

```
get  /           - list
get  /create     - create form
post /create     - create action -> /entity/:id
get  /:id        - show
get  /:id/edit   - edit from
post /:id/edit   - edit action   -> /entity/:id
get  /:id/delete - delete confirmation
post /:id/delete - delete action -> /
```

### basic REST

```
get    /    - list  
post   /    - create
get    /:id - show
put    /:id - update
delete /:id - delete
```