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

### User Interface

### Component List

### Component Description

#### Container

1. LogIn (to be refactored to SignIn)

2. Profile

3. ProfileSettings

4. RepositoryList

5. RepostiroyDetail

6. RepositoryCreate 

#### PopUp

1. SignUp

2. FriendList

3. AddCollaborators

#### Component

1. Sidebar (to be refactored to features folder?)

2. Friend

3. Post

4. Repository


### Component Relation

## Services

### Axios Design

### States
|Model|State|Description|
|------|-----|------------|
|Auth|isLoading|Pending server's response.|
||hasError|Occurs error during communicate with server.|
|Repos|isLoading|Pending server's response.|
||hasError|Occurs error during communicate with server.|
||currentRepo|Currently viewing repository|
||repoList|Currently viewing user's repository list|

### Actions
|Model|Action|Function|
|------|-----|------------|
|Auth|toBeLoaded|Set isLoading true to notify communication with the server is required.|
|Repos|toBeLoaded|Set isLoading true to notify communication with the server is required.|
||getRepoList|Get repository list of `username`.|
||addRepo|Add new repository and put to the server database.|
||changeCollaborators|Modify collaborator list of `repoID`.|
||getRepo|Set current repository to `repository`.|

## Views

### Log In Page (/login)

### User Main Page (/main/:user)

### User Setting Page (/main/:user/settings)

### User Repository List Page (/main/:user/repos)

### Repository Detail Page (/repos/:repoID)

### Repository Create Page (/repos/create)

## Implementation Plan

### BackEnd Development Dependencies

### FrontEnd Development Dependencies

### Task Distribution Table

## Testing Plan

### Unit Testing

### Functional Testing

### Integration Testing