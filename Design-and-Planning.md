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

### Component Relation

## Services

### Axios Design

### States
|Model|State|Description|
|------|-----|------------|
|Repos|isLoading|Pending server's response.|
||hasError|Occurs error during communicate with server.|
||currentRepo|Currently viewing repository|
||repoList|Currently viewing user's repository list|

### Actions
|Model|Action|Function|
|------|-----|------------|
|Repos|toBeLoaded|Set isLoading true to notify communication with the server is required.|
||getRepoList|Get repository list of `username`.|
||addRepo|Add new repository and put to the server database.|
||changeCollaborators|Modify collaborator list of `repoID`.|
||getRepo|Set current repository to `repository`.|

## Views

### Log In Page (/login)

## Implementation Plan

### BackEnd Development Dependencies

### FrontEnd Development Dependencies

### Task Distribution Table

## Testing Plan

### Unit Testing

### Functional Testing

### Integration Testing