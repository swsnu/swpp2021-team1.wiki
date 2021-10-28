**ReJourN - Team 1**  

**Design and Planning Document**  

**10/24/2021, Version 1.0**  
  
  
### Document Revision History  
- Rev. 1.0 2021-10-24 - initial version
  
## System Architecture  

## Backend

### Model ER-Diagram

### Table Schema

### API

## Frontend

### Component List

### Component Description

#### Container

1. SignIn

Sign in to access ReJourN service.  
User should confirm email and password to sign in.  
User can sign up if he/she doesn't have account by clicking Sign Up button.  

2. Profile

3. ProfileSettings

4. RepositoryList

Viewing `user`'s repository list.  
`user` can be user him/herself or friends or someone else.  
User can see `user`'s profile on the top of the page and `user`s repository below the profile.  
User can click repository to redirect repository detail page.  
If user is the owner of `user` account, user can click + button to create repository.  

5. RepostiroyDetail

Viewing detailed part of repository.  
User can watch repository's name, travel period, place and collaborators.  
There would be Group, Mine, Settings button.  
Each button chages tab to Group/Mine/Settings.  

6. RepositoryCreate 

Creating repository.  
User can select repository name, travel period, place and collaborators.  
User can invite collaborators by clicking add collaborator button to pops up AddCollaborator.  
There is validation check for repository name, travel period.  
Redirect to RepositoryDetail if confirm create.

7. RepositorySettings

Editing repository information.  
User can edit repository name, travel period, place and collaborators.  
Also user can edit visibility of repository.  
User can delete repository if he/she is owner of the repository.  
User can leave repository if he/she is collaborator of the repository.  

#### PopUp

1. SignUp

User can sign up with email, password, username, full name.  
Username cannot be duplicated to other user.  
User confirm form with validation check.  
If user success to sign up, user redirect immediately to main page of account.  

2. FriendList

3. AddCollaborators

Pop up for Adding collaborators.  
User can search their friend by `username` to invite repository.  
Easily delete or add collaborator list by searching and clicking.  

#### Component

1. Sidebar (to be refactored to features folder?)

2. Friend

3. Post

4. Repository

Repository representation component for specific `repository` data.  
It has repository name, travel period, and collaborator `username`s.  
Rendered by RepositoryList.  

### Component Relation

[View Detail](https://app.moqups.com/lKxvXrZUaaJxWTiS75hmSxT134ner2GU/edit/page/a1d1341ad)

## Services

### Axios Design

### States
|Model|State|Description|
|------|-----|------------|
|Auth|isLoading|Pending server's response.|
||hasError|Occurs error during communicate with server.|
||account|User's account info. `null` if user doesn't sign in|
|Repos|isLoading|Pending server's response.|
||hasError|Occurs error during communicate with server.|
||currentRepo|Currently viewing repository|
||repoList|Currently viewing user's repository list|

### Actions
|Model|Action|Function|
|------|-----|------------|
|Auth|toBeLoaded|Set isLoading true to notify communication with the server is required.|
||handleError|Set hasError false after handling errors.|
||signIn|Request server to user can sign in with email and password.|
||signUp|Request server to user can sign up with the user informations.|
|Repos|toBeLoaded|Set isLoading true to notify communication with the server is required.|
||handleError|Set hasError false after handling errors.|
||getRepoList|Get repository list of `username`.|
||addRepo|Add new repository and put to the server database.|
||changeCollaborators|Modify collaborator list of `repoID`.|
||getRepo|Load repository info from server by `repoID` and set current repository.|
||editRepo|Edit repository name, period, place of `repoID`.|
||deleteRepo|Delete repository of `repoID`.|
||editSettings|Edit repository settings(visibility) of `repoID`.|

## Views

### Log In Page (/login)

### User Main Page (/main/:user)

### User Setting Page (/main/:user/settings)

### User Repository List Page (/main/:user/repos)

### Repository Detail Page (/repos/:id)

### Repository Create Page (/repos/create)

## Implementation Plan

### BackEnd Development Dependencies

### FrontEnd Development Dependencies

### Task Distribution Table

## Testing Plan

### Unit Testing
In each sprint, we will maintain over 80% coverage of unit testing in every code fragments. We will test FrontEnd and BackEnd codes by following framework :

- Jest/Enzyme for FrontEnd unit test
- Django for BackEnd unit test


### Integration Testing
In each sprint, we will test against complex requests for BackEnd API. Also, we will test the interaction of components for each url for FrontEnd web page. We will test each sides by following framework :

- Jest/Enzyme for FrontEnd integration test
- Django for BackEnd integration test

### Acceptance Testing
In each sprint, we will mock client-side actions to check that the implemented service conforms to the specification. Those tests are only done on the frontend. We will test by following framework :

- Jest/Nightmare for acceptance test