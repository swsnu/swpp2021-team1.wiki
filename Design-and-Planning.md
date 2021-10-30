**ReJourN - Team 1**  

**Design and Planning Document**  

**10/24/2021, Version 1.0**  
  
  
### Document Revision History  
- Rev. 1.0 2021-10-24 - initial version
  
## System Architecture  

## Backend

### Model ER-Diagram

### Django Model Schema
[View Detail](https://app.moqups.com/qXu3pfH3aO5Pa467voJqiOJHYINiiBmI/view/page/a4aa60ece)

<img width="641" alt="KakaoTalk_20211030_095958437" src="https://user-images.githubusercontent.com/62324495/139515335-ebdc0b3b-a1fa-4eb4-8e52-6d0ab2e3e010.png">

### API
url | method | parameter | result
-- | -- | -- | --
/api/token/ | GET | - | 쿠키의 'csrftoken' 속성 값에 csrf token 값이 저장됨.
/api/session/| GET | - | 해당 session이 로그인 상태일 때 -> { username : string(max_length=150), bio : string(max_length=500), profile_picture? : string, visibility : enum(public:0, friends_only:1, private:2), real_name : string(max_length=150), email : string } / 해당 session이 로그인 상태가 아닐 때 -> 401 response
/api/signin/ | POST | { username : string(max_length=150), password : string } | { username : string(max_length=150), bio : string(max_length=500), profile_picture? : string, visibility : enum(public:0, friends_only:1, private:2), real_name : string(max_length=150), email : string }
/api/signout/ | GET | - | -
/api/users/ | POST | { username : string(max_length=150), bio : string(max_length=500), profile_picture? : string, visibility : enum(public:0, friends_only:1, private:2), real_name : string(max_length=150), email : string, password : string } | { username : string, bio : string, profile_picture? : string, visibility : enum(public:0, friends_only:1, private:2), real_name : string, email : string }
/api/users/\<str:username\>/ | DELETE | - | -
| | PUT | { username : string(max_length=150), bio : string(max_length=500), profile_picture? : string, visibility : enum(public:0, friends_only:1, private:2), real_name : string(max_length=150), email : string, password : string } | { username : string, bio : string, profile_picture? : string, visibility : enum(public:0, friends_only:1, private:2), real_name : string, email : string}
| | GET | - | User 본인 여부, Public, Friends, Private에 따른 정보만 선별해서 담은 User -> { username : string, bio : string, profile_picture? : string, visibility : enum(public:0, friends_only:1, private:2), real_name? : string, email? : string, friends? : list( { username : string, profile_picture? : string, bio : string } ) }
/api/users/\<str:username\>/friends/ | GET | - | User 본인이거나, 공개 범위가 Public이거나, 공개 범위가  Friends이고 본인이 friend일 때 -> list( { username : string, profile_picture? : string, bio : string } ) / 공개 범위가 Friends이고 본인이 friend가 아닐 때, 공개 범위가 friend일 때 -> 403 response
/api/users/\<str:username\>/friends/\<str:username\>/  | POST | - | -
| | DELETE | - | -
/api/repositories/ | POST | { repo_name : string(max_length=120), owner : string(max_length=150), travel_start_date : string("{년도}-{월}-{일}"), travel_end_date : string("{년도}-{월}-{일}"), visibility : enum(public:0, friends_only:1, private:2), collaborators : list( { username : string(max_length=150) }) } |  { repo_id : int, repo_name : string, owner : string, travel_start_date : string("{년도}-{월}-{일}"), travel_end_date : string("{년도}-{월}-{일}"), visibility : enum(public:0, friends_only:1, private:2), collaborators : list( { username : string, profile_picture? : string, bio : string } ) }
| /api/repositories/?username={username} | GET | - | Collaborators 여부, 공개 범위에 따라 공개 가능한 repository만 담은 특정 user의 Repository list -> list( { repo_id : int, repo_name : string, owner : string, travel_start_date : string("{년도}-{월}-{일}"), travel_end_date : string("{년도}-{월}-{일}"), visibility : enum(public:0, friends_only:1, private:2), collaborators : list( { username : string, profile_picture? : string, bio : string } ) )
| /api/repositories/?owner={username} | GET | - | Collaborators 여부, 공개 범위에 따라 공개 가능한 repository만 담은 특정 user가 owner인 Repository list -> list( { repo_id : int, repo_name : string, owner : string, travel_start_date : ("{년도}-{월}-{일}"), travel_end_date : ("{년도}-{월}-{일}"), visibility : enum(public:0, friends_only:1, private:2), collaborators : list( { username : string, profile_picture? : string, bio : string } ) )
/api/repositories/\<int:repo_id\>/ | GET | - | user가 Collaborators인 경우, 공개 범위가 Public인 경우, 공개 범위가 Friends이고 user가 friend인 경우 -> { repo_id : int, repo_name : string, owner : string, travel_start_date : string("{년도}-{월}-{일}"), travel_end_date : string("{년도}-{월}-{일}"), visibility : enum(public:0, friends_only:1, private:2), collaborators : list( { username : string(max_length=150), profile_picture? : string, bio : string } ) } / 공개 범위가 Friends이고 user가 friend가 아닌 경우, 공개 범위가 Private인 경우 -> 403 response
| | DELETE | - | -
| | PUT | { repo_name : string(max_length=120), owner : string(max_length=150), string("{년도}-{월}-{일}"), travel_end_date : string("{년도}-{월}-{일}"), visibility : enum(public:0, friends_only:1, private:2) } | { repo_id: int, repo_name : string(max_length=120), owner : string(max_length=150), string("{년도}-{월}-{일}"), travel_end_date : string("{년도}-{월}-{일}"), visibility : enum(public:0, friends_only:1, private:2), collaborators : list( { username : string(max_length=150), profile_picture? : string, bio : string } ) }
| /api/repositories/\<int:repo_id\>/collaborators/ | GET | - | user가 Collaborators인 경우, 공개 범위가 Public인 경우, 공개 범위가 Friends이고 user가 friend인 경우 -> list( { username : string, profile_image? : string, bio : string } ) / 공개 범위가 Friends이고 유저가 friend가 아닌 경우, 공개 범위가 Private인 경우 -> 403 response
| | POST | list ( { username : string(max_length=150) } ) | 초대 가능한 경우 -> - , user가 해당 repository의 collaborator가 아니어서 초대 불가능한 경우 -> 403 response
| /api/repositories/\<int:repo_id\>/collaborators/\<str:username\>/ | DELETE | - | 본인인 경우: - , 본인이 아닌 경우: 403 response

## Frontend

### Component Relation

[View Detail](https://app.moqups.com/lKxvXrZUaaJxWTiS75hmSxT134ner2GU/edit/page/a1d1341ad)

### Component Description

#### Container

1. `SignIn`

Sign in to access ReJourN service.  
User should confirm email and password to sign in.  
User can sign up if he/she doesn't have account by clicking Sign Up button.  

2. `Sidebar`

# 수빈아 이것만 좀 채워줘.

3. `Profile`

Display profile information such as profile image, bio, username, display name, repository number, post number and friends number.
Post list or repository list will be placed below this component depending on user presses repository number or post number.
User can click friends number and FriendList will pops up.

4. `ProfileSettings`

Editing user's information.  
User can edit profile image, bio, username, display name, email and password.
Also, user can edit visibility of account.
User can leave ReJourN service if he/she want.

5. `RepositoryList`

Viewing `user`'s repository list.  
`user` can be user him/herself or friends or someone else.  
User can see `user`'s profile on the top of the page and `user`s repository below the profile.  
User can click repository to redirect repository detail page.  
If user is the owner of `user` account, user can click + button to create repository.  

6. `RepositoryDetail`

Viewing detailed part of repository.  
User can watch repository's name, travel period, place and collaborators.  
There would be Group, Mine, Settings button.  
Each button chages tab to Group/Mine/Settings.  

7. `RepositoryCreate`

Creating repository.  
User can select repository name, travel period, place and collaborators.  
User can invite collaborators by clicking add collaborator button to pops up AddCollaborator.  
There is validation check for repository name, travel period.  
Redirect to RepositoryDetail if confirm create.

8. `RepositorySettings`

Editing repository information.  
User can edit repository name, travel period, place and collaborators.  
Also user can edit visibility of repository.  
User can delete repository if he/she is owner of the repository.  
User can leave repository if he/she is collaborator of the repository.  

#### PopUp

1. `SignUp`

User can sign up with email, password, username, profile image, display name and bio.  
Username cannot be duplicated to other user.  
User must confirm form with validation check.  
If user success to sign up, user redirect immediately to main page of account.  

2. `FriendList`

List of friends component.
When user clicks friends number in profile, this will be pop-up.

3. `AddCollaborators`

Pop up for Adding collaborators.  
User can search their friend by `username` to invite repository.  
Easily delete or add collaborator list by searching and clicking.  

#### Component

1. `Friend`

This component represent a user's friend's profile summary.
It has username, display name and profile picture.
If user click this component, user will be redirected to main page of the friend.

2. `Repository`

This component represent a repository summary.  
It has repository name, travel period, and collaborator `username`s.  
Rendered by RepositoryList.  

## Services

### Axios Design
- [View Detail](https://app.moqups.com/efVsXIPkglTpgBq1CCzBp14jq9iHxK93/view/page/ad64222d5)

![Axios Diagram](https://i.imgur.com/fRoovFb.png)
> Screenshot last updated on 10/30 Sat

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
||fetchUser||
|Repos|toBeLoaded|Set isLoading true to notify communication with the server is required.|
||handleError|Set hasError false after handling errors.|
||fetchRepositories|Get repository list of `username`.|
||createRepository|Add new repository and put to the server database.|
||editRepository|Edit repository name, period, place, settings of `repoID`.|
||removeRepository|Delete repository of `repoID`.|
||addCollaborators|Modify collaborator list of `repoID`.|
||fetchRepository|Load repository info from server by `repoID` and set current repository.|

## Views

### Sign In Page (`/signin`)
![Sign In Page](https://i.imgur.com/bu4XqRH.png)

### Sign Up Page (`/signin` - popup)
![Sign Up Page](https://i.imgur.com/7QPMsSV.png)

### User Main Page (`/main/:user`)

### User Setting Page (`/main/:user/settings`)

### User Repository List Page (`/main/:user/repos`)

## Implementation Plan

Field | Features | Difficulties | Sprint | Assignee
-- | -- | -- | -- | --
**Main(Profile)** | Redirect to user’s main page when logged in | 3 | 2 | 송수빈, 이유나
_Note_|FrontEnd : Profile(main, settings), Friends & BackEnd : /api/users/, /api/users/:username/friends
**Sign Up** | Sign up | 2 | 2 | 김진영, 이유나
**Sign In**| Sign in | 1 | 2 | 김도현, 송수빈
**Repository**| Managing repository create, list, detail part | 3 | 2 | 김도현,김진영
_Note_|FrontEnd : Repository page(create, list, detail, setting) & BackEnd : /api/repositories
**Post**| Managing post create, list, detail part | 4 | 3 |  
_Note_|FrontEnd : Post page(create, list, detail) & BackEnd : /api/posts
**Photos**| Uploading, saving, loading photos(optional: editing photo) | 5 | 3 |  
_Note_|FrontEnd : PhotoList, FocusedPhoto & BackEnd : /api/photos
**Discussion** | Managing discussion create, list detail part | 2 | 3 |  
_Note_|FrontEnd : Detail page(create, list, detail) & BackEnd :/api/discussions
**Comment** | Managing comment for both posts and discussions / Managing ‘Likes’ | 1 | 3 |  
_Note_|FrontEnd : Comment(create, list), Likes(do, undo, counts) & BackEnd : /api/comments/
**Label** | Creating labels and attaching labels to photos / Providing short flip comment for each photos | 5 | 4 |  
_Note_|FrontEnd : Label(list, detail), Place(list, detail) & BackEnd : /api/labels/mine, /api/labels/places
**Route** | Using external map API / Providing drag&drop route editor for travel plan / Route presentation **Challenging** | 5 | 4 |  
**Fork**| Fork other repo’s route | 2 | 4 |  
**Feed** | Feed content | 4 | 5 |  
**Search**| ExploreTab for searching others’ posts and repositories | 3 | 5 |  
_Note_|FrontEnd : ExploreTab, Search & BackEnd : /api/explore
**Notification**| Managing notifications | 4 | 5 |  
_Note_|FrontEnd : NoticeList(sending, approving) & BackEnd : /api/notifications
**Wrap-up**| Design, Testing, Report, Presentation | - | 1~5 |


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