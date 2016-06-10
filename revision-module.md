### plot

- entity can have revisions
- changes are logged in as revisions
- new revision can be submitted for approval
- revision changes can be approved to update an entity

### scenarios

1. no one can create revisions (history log)
  - every edit update will create historic revision
2. no one can edit directly (persistent content)
  - owner and supervisor can create revisions, which will wait for approval of second party
3. anyone can create revision (crowd redaction)
  - owner can approve
  - owner can edit as usual