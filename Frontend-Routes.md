## Frontend Routes

The single page app will have the following general organization:
+ `Root`
  + `App`
    + `Header`
    + variable content depending on current route
    + `Footer`

`App` will render the following routes between `Header` and `Footer` elements.

+ `/`
  + `Home`
+ `/login`
  + `LoginFormContainer`
+ `/register`
  + `RegistrationFormContainer`
+ `user/:id`
  + `UserProfileContainer`
+ `project/:projectId`
  + `ProjectContainer`
+ `project/new`
  + `ProjectCreateFormContainer`
+ `project/:projectId/edit`
  + `ProjectEditFormContainer`


 