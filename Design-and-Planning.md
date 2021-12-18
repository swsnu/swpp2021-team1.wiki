- **ReJourN - Team 1**  

  **Design and Planning Document**  

  **12/15/2021, Version 1.3**  


  ### Document Revision History  
  - Rev. 1.0 2021-10-24 - initial version
  - Rev. 1.1 2021-11-13 - add states/actions, edit component relation, add component description, add API, edit ER-Diagram/Django Model Schema, edit implementation plan, add page views for sprint 3.
  - Rev. 1.2 2021-11-18 - edit `put` method in photo API.
  - Rev. 1.3 2021-11-27 - add states/actions, edit component relation, add component description, add API, edit ER-Diagram/Django Model Schema, edit implementation plan, add page views for sprint 4.
  - Rev. 1.4 2021-12-11 - add states/actions, edit component relation, add component description, add API, edit ER-Diagram/Django Model Schema, edit implementation plan for sprint 5. edit system architecture description.
  - Rev. 1.5 2021-12-15 - add and modify page views to final version.

  ## System Architecture  

  ![image](https://user-images.githubusercontent.com/62324495/146015066-516573e8-bc38-4487-99dc-16786cc6d69c.png)

  ## Backend

  ### Model ER-Diagram
  [View Detail](https://app.moqups.com/qXu3pfH3aO5Pa467voJqiOJHYINiiBmI/view/page/aebb67364)

  ![image](https://user-images.githubusercontent.com/62324495/145668277-d82e3e8c-58e7-4e2a-a8d0-89cdb873d5ba.png)

  ### Django Model Schema
  [View Detail](https://app.moqups.com/qXu3pfH3aO5Pa467voJqiOJHYINiiBmI/view/page/a4aa60ece)

  ![image](https://user-images.githubusercontent.com/62324495/145668359-ee9f1573-6609-4287-9dc1-0db37cce5218.png)

  ### API

  #### table

  | url                                                          | method |                          parameter                           |                            result                            |
  | :----------------------------------------------------------- | :----: | :----------------------------------------------------------: | :----------------------------------------------------------: |
  | /api/token/                                                  |  GET   |                              -                               |                              -                               |
  | /api/session/                                                |  GET   |                              -                               | { username, bio, profile_picture?, visibility, real_name, email } |
  | /api/signin/                                                 |  POST  |                    { username, password }                    | { username, bio, profile_picture?, visibility, real_name, email } |
  | /api/signout/                                                |  GET   |                              -                               |                              -                               |
  | /api/users/                                                  |  POST  |  { username, bio, visibility, real_name, email, password }   | { username, bio, profile_picture?, visibility, real_name, email } |
  | /api/users/:username/                                        | DELETE |                              -                               |                              -                               |
  |                                                              |  PUT   |  { username, bio, visibility, real_name, email, password }   | { username, bio, profile_picture?, visibility, real_name, email } |
  |                                                              |  GET   |                              -                               | { username, bio, profile_picture?, visibility, real_name?, email?, friends? : list( { username, profile_picture?, bio } ) } |
  | /api/users/:username/profile-picture/                        |  POST  |                     FILES[image] : file                      |                     { profile_picture }                      |
  |                                                              | DELETE |                              -                               |                              -                               |
  | /api/users/:username/friends/                                |  GET   |                              -                               |         list( { username, profile_picture?, bio } )          |
  | /api/users/:username/<br/>friends/:username/                 |  POST  |                              -                               |         list( { username, profile_picture?, bio } )          |
  |                                                              | DELETE |                              -                               |         list( { username, profile_picture?, bio } )          |
  | /api/repositories/                                           |  POST  | { repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators : list( { username } ) } | { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators : list( { username, profile_picture?, bio } ), travel } |
  | /api/repositories/<br/>?username={username}                  |  GET   |                              -                               | list( { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators : list( { username, profile_picture?, bio } ), travel } ) |
  | /api/repositories/<br/>?owner={username}                     |  GET   |                              -                               | list( { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators : list( { username, profile_picture?, bio } ), travel ) |
  | /api/repositories/:repo_id/                                  |  GET   |                              -                               | { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators : list( { username, profile_picture?, bio } ), travel } |
  |                                                              | DELETE |                              -                               |                              -                               |
  |                                                              |  PUT   | { repo_name, owner, travel_start_date, travel_end_date, visibility } | { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators, profile_picture?, bio } ) } |
  | /api/repositories/<br/>:repo_id/collaborators/               |  GET   |                              -                               |          list( { username, profile_image?, bio } )           |
  |                                                              |  POST  |                    list ( { username } )                     |          list( { username, profile_image?, bio } )           |
  | /api/repositories/:repo_id/<br/>collaborators/:username/     | DELETE |                              -                               |          list( { username, profile_image?, bio } )           |
  | /api/repositories/:repo_id/photos/                           |  GET   |                              -                               | { list( { photo_id, repo_id, image, post_time, tag, uploader, labels: list({ label_id, label_name }) } ) |
  | /api/repositories/:repo_id/photos/<br/>?start_date={YYYY-MM-DD}<br/>&end_date={YYYY-MM-DD}<br/>&label={label_name}<br/>&place={place_name} |  GET   |                              -                               | list ( { photo_id, image, post_time, tag, uploader, labels : list ( { label_id, label_name } ), place_name, place_address } ) |
  |                                                              |  POST  |                  FILES[image] : list(file)                   | list( { photo_id, repo_id, image, post_time, tag, uploader, labels: list({ label_id, label_name }) } ) |
  |                                                              | DELETE |                     list( { photo_id } )                     | list( { photo_id, repo_id, image, post_time, tag, uploader, labels: list({ label_id, label_name }) } ) |
  | /api/repositories/:repo_id/<br/>photos/:photo_id/            |  PUT   |                           { tag }                            |    { photo_id, repo_id, image, post_time, tag, uploader }    |
  | /api/repositories/:repo_id/photos/<br/>?post_time={post_time}<br/>&label={label}&place={place} |  GET   |                              -                               |     list ( photo_id, image, post_time, tag, uploader } )     |
  | /api/repositories/<br/>:repo_id/discussions/                 |  GET   |                              -                               | list( { discussion_id, repo_id, author : { username, bio, profile_picture? }, title, post_time ) } ) |
  |                                                              |  POST  |                       { title, text }                        | { discussion_id, repo_id, author : { username, bio, profile_picture? }, title, text, post_time, comments } |
  | /api/discussions/:discussion_id/                             |  GET   |                              -                               | { discussion_id, repo_id, author : { username, bio, profile_picture? }, title, text, post_time, comments : list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) } |
  |                                                              |  PUT   |                       { title, text }                        | { discussion_id, repo_id, author : { username, bio, profile_picture? }, title, text, post_time, comments : list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) } |
  |                                                              | DELETE |                              -                               |                              -                               |
  | /api/discussions/:discussion_id/<br/>comments/               |  GET   |                              -                               | list( { comment_id, parent : id, author : { username, bio, profile_picture? }, text, post_time } ) |
  |                                                              |  POST  |                           { text }                           | list ( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) |
  | /api/discussions/:discussion_id/<br/>comments/:discussion_comment_id/ |  GET   |                                                              | { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } |
  |                                                              |  PUT   |                           { text }                           | list ( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) |
  |                                                              | DELETE |                              -                               | list ( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) |
  | /api/users/:username/posts/                                  |  GET   |                              -                               | list( { post_id, repo_id, author : { username, bio, profile_picture? }, title, post_time, photos : list( { photo_id , local_tag, image } ) ) |
  | /api/repositories/:repo_id/posts/                            |  GET   |                              -                               | list( { post_id, repo_id, author : { username, bio, profile_picture? }, title, post_time, photos : list ( { photo_id, local_tag, image } ), post_type ) |
  |                                                              |  POST  | { title(max_length=120), text(max_length=1000), photos : list( { photo_id, local_tag } ), post_type? } | { post_id, repo_id, author : { username, bio, profile_picture? }, title, text, post_time, photos : list( { photo_id, local_tag, image } ), comments, post_type } |
  |                                                              |  PUT   |                     {post_type, travel}                      |                              -                               |
  | /api/posts/:post_id/                                         |  GET   |                              -                               | { post_id, repo_id, author : { username, bio, profile_picture? }, title, text, post_time, photos : list( { photo_id, local_tag, image } ) , comments : list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ), post_type } |
  |                                                              |  PUT   |  { title, text, photos : list ( { photo_id, local_tag } ) }  | { post_id, repo_id, author : { username, bio, profile_picture? }, title, text, post_time, photos : list ( { photo_id, local_tag, image } ), comments : list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ), post_type } |
  |                                                              | DELETE |                              -                               |                              -                               |
  | /api/posts/:post_id/<br/>comments/                           |  GET   |                              -                               | list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) |
  |                                                              |  POST  |                           { text }                           | list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) |
  | /api/posts/:post_id/<br/>comments/:post_comment_id/          |  GET   |                              -                               | { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } |
  |                                                              |  PUT   |                           { text }                           | list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) |
  |                                                              | DELETE |                              -                               | list( { comment_id, parent_id, author : { username, bio, profile_picture? }, text, post_time } ) |
  | /api/repositories/:repo_id/labels/                           |  GET   |                              -                               |              list ( { label_id, label_name } )               |
  |                                                              |  POST  |                 {label_name(max_length=120)}                 |              list ( { label_id, label_name } )               |
  | /api/repositories/:repo_id/<br/>labels/:label_id/            |  PUT   |                 {label_name(max_length=120)}                 |              list ( { label_id, label_name } )               |
  |                                                              | DELETE |                              -                               |              list ( { label_id, label_name } )               |
  | /api/repositories/:repo_id/<br/>labels/:label_id/photos/     |  GET   |                              -                               | list ( { repo_id, photo_id, image, post_time, tag, uploader, labels : list( { label_id, label_name } ) |
  |                                                              |  PUT   |                    list ( { photo_id } )                     | list ( { repo_id, photo_id, image, post_time, tag, uploader, labels: list( { label_id, label_name } ) } ) |
  | /api/region-search/?query={query_string}                     |  GET   |                              -                               |             list({place_id, formatted_address})              |
  | /api/repositories/:repo_id/route/                            |  GET   |                              -                               | {repo_id, not_assigned: list({photo_id, repo_id, image, post_time, tag, uploader}), places: list({place_id, place_name, place_address, latitude, longitude, photos}), region: {region_address, place_id, latitude, longitude, north, south, west, east}} |
  |                                                              |  POST  |                   {place_id} or {repo_id}                    |                              -                               |
  | /api/repositories/:repo_id/route/<br/>places-search/?query={query_string} |  GET   |                              -                               |          list({place_id, formatted_address, name?})          |
  | /api/repositories/:repo_id/<br/>route/places/:place_id/      |  POST  |                              -                               | list({place_id,  place_name, place_address, latitude, longitude, photos : list({photo_id, repo_id, image, post_time, tag, uploader})}) |
  | /api/repositories/<br/>:repo_id/route/places/                |  PUT   | list({place_id,  place_name, place_address, latitude, longitude, text?, time?, thumbnail?, photos:list({photo_id, repo_id, image, post_time, tag, uploader})} | {not_assigned : list({photo_id, repo_id, image, post_time, tag, uploader}), places: list({place_id,  place_name, place_address, latitude, longitude, text?, time?, thumbnail?, photos : list({photo_id, repo_id, image, post_time, tag, uploader})} |
  | /api/repositories/:repo_id/travel/                           |  GET   |                              -                               | { region : { region_address, place_id, latitude, longitude, east, west, south, north }, route : list ( { place_id, place_name?, place_address, text?, latitude, longitude, thumbnail?, photos : list ( photo_id, image, post_time, tag?, uploader ) } ) } |
  | /api/notifications/                                          |  GET   |                              -                               | list( { notification_id, time, classification, from_user : { username, bio, profile_picture}, repository? : {repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators, travel }, post? : { post_id, repo_id, author : list( { username, bio, profile_picture } ), title, post_time, photos }, discussion? : { discussion_id, repo_id, author : { username, bio, profile_picture }, title, post_time }, count?, new : boolean } ) |
  |                                                              | DELETE |                              -                               | list( { notification_id, time, classification, from_user : { username, bio, profile_picture}, repository? : { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators, travel }, post? : { post_id, repo_id, author : list( { username, bio, profile_picture } ), title, post_time, photos }, discussion? : { discussion_id, repo_id, author : { username, bio, profile_picture }, title, post_time }, count?, new : boolean } ) |
  | /api/notifications/<br/>?notice_type=FRIEND_REQUEST / INVITATION |  GET   |                              -                               | list( { notification_id, time, classification, from_user : { username, bio, profile_picture}, repository? : { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators, travel }, new : } ) |
  | /api/notifications/:notification_id/                         |  POST  |                           {answer}                           | list( { notification_id, time, classification from_user : { username, bio, profile_picture}, repository? : { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators, travel }, post? : { post_id, repo_id, author : list( { username, bio, profile_picture } ), title, post_time, photos }, discussion? : { discussion_id, repo_id, author : { username, bio, profile_picture }, title, post_time }, count?, new : boolean } ) |
  |                                                              | DELETE |                              -                               | list( { notification_id, time, classification, from_user : { username, bio, profile_picture} , repository? : { repo_id, repo_name, owner, travel_start_date, travel_end_date, visibility, collaborators, travel }, post? : { post_id, repo_id, author : list( { username, bio, profile_picture } ), title, post_time, photos }, discussion? : { discussion_id, repo_id, author : { username, bio, profile_picture }, title, post_time }, count?, new } ) |
  | /api/session/notifications/                                  |  GET   |                              -                               |                          { count }                           |
  | /api/explore/users/<br/>?query={username}                    |  GET   |                              -                               |            list({username, bio, profile_picture})            |
  | /api/explore/repositories/<br/>?query={repo_name}            |  GET   |                              -                               | list({repo_id, repo_name, region_address, places: list{place_id, place_name, place_address}}) |
  | /api/explore/regions/<br/>?query={region}                    |  GET   |                              -                               | list({repo_id, repo_name, region_address, places: list{place_id, place_name, place_address}}) |
  | /api/feeds/                                                  |  GET   |                              -                               | list( { post_id, repo_id, author: list({username, bio, profile_picture}), title, text, photos: list{photo_id, local_tag, image}, region, post_type, post_time } ) |

  #### status code

   * 200 : Normal response for GET request.
   * 201 : Normal data add / modify for PUT, POST request.
   * 202 : Normal data delete for DELETE request.
   * 204 : Normal response for GET /api/token/.
   * 400 ( HttpResponseBadRequest() ) : When essential attribute does not exist in request data.
   * 401 ( HttpResponseNotLoggedIn() ) : When a not logged-in client requests for log-in needed service.
   * 403 ( HttpResponseNoPermission() ) : Response for requests that has no permission.
   * 404 ( HttpResponseNotExist() ) : When appropriate data for the request does not exist.
   * 405 ( HttpResponseNotAllowed() ) : Response for not allowed methods.
   * 410 ( HttpResponseInvalidInput() ) : When data with POST / PUT request include an invalid value.
   * 411 ( HttpResponseAlreadyProcessed() ) : When the request is already operated because of concurrency problem.

  status_code priority : 405 > 401 > 403 > 404 > 400 > 410 > 411

  ## Frontend

  ### Component Relation

  [View Detail](https://app.moqups.com/lKxvXrZUaaJxWTiS75hmSxT134ner2GU/edit/page/a1d1341ad)

  ![image](https://user-images.githubusercontent.com/62324495/143670062-bcaed43a-d4a1-4b51-b2b1-54201c2669be.png)

  ### Component Description

  #### Container

  1. `SignIn`

  Sign in to access ReJourN service.  
  User should confirm email and password to sign in.  
  User can sign up if he/she doesn't have account by clicking Sign Up button.  

  2. `Sidebar`

  The sidebar offers navigation between pages. The user can move to posts, repositories, explore, notifications via the sidebar menu.
  At the bottom of the sidebar, it shows the current logged-in user's full name and their profile picture in a small area. The sidebar saves the login session here, and therefore works as a global session manager for the app(including notification session).
  When clicking on the user info, a dropdown menu containing 'Settings' and 'Sign out' shows up. By clicking on 'Settings', the user can move to the Account Settings page. Also, they can sign out of the app by clicking on 'Sign out'.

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
  User can select repository name, travel period, travel region and collaborators.  
  If user was redirected to this page by fork route, travel region would be locked.  
  User can invite collaborators by clicking add collaborator button to pops up AddCollaborator.  
  There is validation check for repository name, travel period.  
  Redirect to RepositoryDetail if confirm create.

  8. `RepositorySettings`

  Editing repository information.  
  User can edit repository name, travel period, place and collaborators.  
  Also user can edit visibility of repository.  
  User can delete repository if he/she is owner of the repository.  
  User can leave repository if he/she is collaborator of the repository.  

  9. `PhotoPreview`

  Viewing summary of repository's photo list.  
  User can add or delete photo by clicking buttons.  

  10. `DiscussionPreview`

  Viewing summary of repository's discussion list.  
  User can redirect to total list of the discussion or create discussion directly by clicking buttons.  

  11. `DiscussionCreate`

  Create discussions for repository.  
  User just fill the title, content and click create button to finish it.  
  Redirect to discussion detail page after finish creating.  

  12. `DiscussionDetail`

  Detailed page for discussion.  
  User can watch title and content of the discussion.  
  User can edit discussion title and content(only for author).  
  User can add comment or edit/delete comment.

  13. `DiscussionList`

  Total discussion list page.  
  Same as discussion preview page except it display all of the discussions for the repository.

  14. `PostPreview`

  Viewing summary of repository's post list.  
  User can redirect to total list of the post or create post directly by clicking buttons.  

  15. `PostCreate`

  Create posts for repository.  
  User need to fill the title, content and choose repository and photos.  
  User can click create button to finish it.  
  Redirect to post detail page after finish creating.  

  16. `PostDetail`

  Detailed page for post.  
  User can watch title, content and photos of the post.  
  User can edit post title and content(only for author).  
  User can add comment or edit/delete comment.

  17. `PostList`

  Total post list page.  
  Same as post preview page except it display all of the post for the repository.

  18. `RoutePreview`

  Summary of travel route.  
  User can redirect to detailed place page, fork route, and experience travel.  
  User can thumbnail image of travel places when mouse over on the place on the map.  

  19. `PlaceDetail`

  Detailed page of travel places.  
  User can add, delete, reorder travel places.  
  User can classify photos by places.  
  User can find edited travel route at the `RoutePreview`.  

  20. `LabelSection`

  Page for classify photos with custom labels.  
  User can add, delete labels and edit label name.  
  User can classify photos by labels. (Many-to-Many)  

  21. `RepositoryHeader`

  Header of repository page.  
  User can turn on/off button at the right-side of title.  
  Then, the repository appears in other users' feed.  

  22. `NotificationList`

  List of notifications for the user.  
  User can click notifications to redirect and check it.  

  23. `Feed`

  Feed tab for the user.  
  User can check recent posts/repositories of friends or trends or etc.  

  24. `Search`

  Search tab for find user or repository.  
  User can find user by name.  
  User can find repository by name.  
  User can find repository by region.  

  25. `Explore`

  Explore page.  
  Render Search and Feed tab.  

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

  Pop up for adding collaborators.  
  User can search their friend by `username` to invite repository.  
  Easily delete or add collaborator list by searching and clicking.  

  4. `AddPhotos`

  Pop up for adding photos.  
  User can browse their file directory and choose multiple image files.  
  User preview which photos he/she selected.  

  5. `FocusedPhoto`

  Pop up for focusing photos.  
  User can edit tags by writing on input fields below.  

  6. `SearchPlace`

  Pop up for searching places.  
  User can select places or region for travel.  

  7. `Travel`

  Pop up for experiencing travel.  
  User can recall travel by watching random photos of each travel places.  
  User can also find corresponding places on the map.  

  #### Component

  1. `Friend`

  This component represent a user's friend's profile summary.  
  It has username, display name and profile picture.  
  If user click this component, user will be redirected to main page of the friend.  

  2. `Repository`

  This component represent a repository summary.  
  It has repository name, travel period, and collaborator `username`s.  
  Rendered by RepositoryList.  

  3. `Photo`

  This component represent a photo summary.  
  It has two modes : focus mode / checking mode.  
  Focus mode let user to be able to focus photos and edit tags.  
  Checking mode let user to be able to check photos and delete/add to posts them.  
  Rendered by PhotoPreview.

  4. `Discussion`

  This component represent a discussion summary.  
  It has discussion title, upload date and author.  
  Rendered by DiscussionPreview / DiscussionList.  

  5. `Post`

  This component represent a post summary.  
  It has post title, upload date, author and thumbnail.  
  Rendered by PostPreview / PostList.  

  6. `PCPhotoSelect`

  This component helps to select photos during creating post.  
  Rendered by PostCreate.  

  7. `Place`

  This component represent a place and photos belonging to the place.  
  This component is draggable.  
  Rendered by PlaceDetail.  

  8. `Notification`

  This component represent notification that does not need to response.  
  Rendered by NotificationList.  

  9. `NotificationResponse`

  This component represent notification that user must have to response.  
  Rendered by NotificationList.  

  10. `FeedEntry`

  This component represent each entries for feed.  
  Rendered by Feed.  

  11. `FeedEntryRepoPost`

  This component is special case of FeedEntry.  
  It represent feed post with repository type.  
  Rendered by Feed.  

  12. `RepositorySearch`

  This component represent each entry of search result for repository.  
  Rendered by Search.  

  ## Services

    ### States

  | Model      | State              | Description                                                  |
  | ---------- | ------------------ | ------------------------------------------------------------ |
  | Auth       | isLoading          | Pending server's response.                                   |
  |            | hasError           | Occurs error during communicate with server.                 |
  |            | account            | User's account info. `null` if user doesn't sign in          |
  |            | currentUser        | Currently viewing user's account information.                |
  | Repos      | isLoading          | Pending server's response.                                   |
  |            | hasError           | Occurs error during communicate with server.                 |
  |            | currentRepo        | Currently viewing repository                                 |
  |            | repoList           | Currently viewing user's repository list                     |
  | Photo      | isLoading          | Pending server's response.                                   |
  |            | hasError           | Occurs error during communicate with server.                 |
  |            | currentPhoto       | Currently viewing photo.                                     |
  |            | photoList          | Currently viewing repository's photo list.                   |
  | Discussion | isLoading          | Pending server's response.                                   |
  |            | hasError           | Occurs error during communicate with server.                 |
  |            | currentDiscussion  | Currently viewing discussion.                                |
  |            | discussionList     | Currently viewing user's / repository's discussion list      |
  | Post       | loading            | Loading Status (`"idle" | "pending" | "succeeded" | "failed"`) |
  |            | currentPost        | Post the user is currently viewing.                          |
  |            | entities           | List of posts of current user/repository.                    |
  | Route      | isLoading          | Pending server's response.                                   |
  |            | isQueryLoading     | Pending server's query response.                             |
  |            | hasError           | Occurs error during communicate with server.                 |
  |            | hasConcurrentError | Occurs concurrent error during editing route.                |
  |            | currentRoute       | Currently viewing route.                                     |
  |            | queryResult        | Result for place search.                                     |
  | Labels     | loading            | Loading Status (`"idle" | "pending" | "succeeded" | "failed"`) |
  |            | entities           | List of labels of current user on the current repository.    |
  | Notices    | isLoading          | Pending server's response.                                   |
  |            | hasError           | Occurs error during communicate with server.                 |
  |            | notifications      | List of notifications of the user.                           |
  |            | count              | Number of new notifications of the user.                     |
  | Search     | isLoading          | Pending server's response.                                   |
  |            | userResult         | List of user search result.                                  |
  |            | repositoryResult   | List of repository search result.                            |
  |            | searchInfo         | Recently searched query and mode.                            |

    ### Actions

  | Model      | Action               | Function                                                     |
  | ---------- | -------------------- | ------------------------------------------------------------ |
  | Auth       | toBeLoaded           | Set isLoading true to notify communication with the server is required. |
  |            | handleError          | Set hasError false after handling errors.                    |
  |            | signIn               | Request server to user can sign in with email and password.  |
  |            | signUp               | Request server to user can sign up with the user informations. |
  |            | addFriends           | Make `username` and `fusername` friends.                     |
  |            | unFriends            | Unfriend `username` and `fusername`.                         |
  |            | switchCurrentUser    | Fetch user information by `username` to switch `currentUser`. |
  |            | fetchSession         | Fetch current logged in user's session information from server. |
  | Repos      | toBeLoaded           | Set isLoading true to notify communication with the server is required. |
  |            | handleError          | Set hasError false after handling errors.                    |
  |            | fetchRepositories    | Get repository list of `username`.                           |
  |            | createRepository     | Add new repository and put to the server database.           |
  |            | editRepository       | Edit repository name, period, place, settings of `repoID`.   |
  |            | removeRepository     | Delete repository of `repoID`.                               |
  |            | addCollaborators     | Modify collaborator list of `repoID`.                        |
  |            | fetchRepository      | Load repository info from server by `repoID` and set current repository. |
  | Photo      | fetchPhotos          | Fetch `repo_id`'s photo list.                                |
  |            | uploadPhotos         | Upload `repo_id`'s photos.                                   |
  |            | editPhotos           | Change list of `photo_id`s' photo tag.                       |
  |            | removePhotos         | Delete list of `photo_id`s' photos.                          |
  |            | assigneLabel         | Assign `labe_id` to list of `photo_id`s' photos.             |
  | Discussion | fetchDiscussions     | Fetch `repo_id`'s discussion list.                           |
  |            | createDiscussion     | Create `repo_id`'s discussion.                               |
  |            | fetchDiscussion      | Fetch `discussion_id`'s discussion.                          |
  |            | editDiscussion       | Change `discussion_id`'s discussion to `discussion` object.  |
  |            | removeDiscussion     | Delete `discussion_id`'s discussion.                         |
  |            | createComment        | Create `discussion_id`'s comment.                            |
  |            | editComment          | Edit `comment_id`'s comment.                                 |
  |            | removeComment        | Delete `comment_id`'s comment.                               |
  | Post       | fetchPostComments    | Fetch comment list of `post_id`                              |
  |            | newPostComment       | Create comment on `post_id`                                  |
  |            | postCommentEdited    | Edit comment `comment_id`, on `post_id`                      |
  |            | postCommentDeleted   | Delete comment `comment_id` on `post_id`                     |
  |            | fetchUserPosts       | Fetch post list of `username`                                |
  |            | fetchRepoPosts       | Fetch post list of `repo_id`                                 |
  |            | newRepoPost          | Create new post on `repo_id`                                 |
  |            | fetchSinglePost      | Fetch detail of post `post_id`                               |
  |            | postEdited           | Edit post `post_id`                                          |
  |            | postDeleted          | Delete post `post_id`                                        |
  | Route      | fetchRoute           | Fetch `repo_id`'s route.                                     |
  |            | addPlace             | Add place_id to route.                                       |
  |            | editPlaces           | Edit places to route.                                        |
  |            | searchRegion         | Get region search result of `querystring`.                   |
  |            | searchPlace          | Get place search result of `querystring`.                    |
  |            | editRegion           | Set `repo_id`'s region to place_id.                          |
  |            | forkRoute            | Set `repo_id`'s route to `forked_repo_id`'s route.           |
  | Labels     | loadLabels           | Fetch the list of labels for current repo + user             |
  |            | newLabel             | Add a new label for current repo + user                      |
  |            | editLabel            | Edit name of an existing label                               |
  |            | deleteOneLabel       | Delete an existing label                                     |
  |            | setLabelsIdle        | Set the `loading` state to `"idle"` so that the labels can be re-loaded |
  | Notices    | fetchSession         | Fetch session for notifications. - number of new notifications. |
  |            | fetchNotifications   | Fetch all notifications for user                             |
  |            | responseNotification | Response `yes` or `no` answer to specific `notification_id`  |
  | Search     | saveSearchInfo       | Save search info to `searchInfo` state.                      |
  |            | searchUser           | Search user by name and save result.                         |
  |            | searchRepository     | Search repository by name and save result.                   |
  |            | searchRegion         | Search repository by region and save result.                 |

  


  ## Views

  ### Sign In Page (`/login`)

  ![image](https://user-images.githubusercontent.com/80395847/146186639-6e39ec65-4a10-4c7d-ab7b-85630f3e15f0.png)

  ### Sign Up Page (`/login` - popup)![image](https://user-images.githubusercontent.com/80395847/146186714-a6542c7b-0a06-4164-a367-b5d518725151.png)

  ### User Main Page (`/main/:username`)

  ![image](https://user-images.githubusercontent.com/80395847/146193755-4b1d564c-7dea-4f56-9b50-096e72e217c3.png)

  ### User Setting Page (`/main/:username/setting`)

  ![image](https://user-images.githubusercontent.com/80395847/146188223-d145ee27-ff0c-4edf-a477-718c42ba0214.png)

  ### Friend List (`/main/:username` - popup)

  ![image](https://user-images.githubusercontent.com/80395847/146188145-9ef32e0f-0e81-4fb3-b033-779c70822413.png)

  ### User Repository List Page (`/main/:username/repos`)

  ![image](https://user-images.githubusercontent.com/80395847/146187956-84335158-4784-4be1-8d7d-f8182a04ee1e.png)

  ### Create Repository Page (`/repos/create`)

  ![image](https://user-images.githubusercontent.com/80395847/146187698-2834ec36-08b1-430a-befc-288e08bee4e2.png)

  ![image](https://user-images.githubusercontent.com/80395847/146187873-4e12adec-1e70-46de-9580-53bb8d17024c.png)

  ### Repository Detail Page (`/repos/:repo_id`)

  ![image](https://user-images.githubusercontent.com/80395847/146192354-a5372cb1-165c-46c2-a16b-326c07f752b3.png)

  Travel 

  ![image](https://user-images.githubusercontent.com/80395847/146192977-fb79c396-7cc3-406f-a6c5-0213d9371c0a.png)

  ### Post Detail Page (`/posts/:post_id`)

  ![image](https://user-images.githubusercontent.com/80395847/146192551-e66287d0-7984-4c2c-87a1-02947f680806.png)

  ### Create Post Page

  - `/main/:username/create` : When entered from the user main page
  - `/repos/:repo_id/posts/create` : When entered from the repository detail page

  ![image](https://user-images.githubusercontent.com/80395847/146191701-fc2c06d3-d343-4015-a868-82788fc0ebd4.png)

  ### Discussion Detail Page (`/repos/:repo_id/discussion/:discussion_id`)

  ![image](https://user-images.githubusercontent.com/80395847/146190680-e0222aaf-5f8d-445b-8132-105ff6cbb4b8.png)

  ### Discussion List Page (`/repos/:repo_id/discussion`)

  ![image](https://user-images.githubusercontent.com/80395847/146191081-3e99e777-ac45-4ed5-b249-c9b086152493.png)

  ### Create Discussion Page (`/repos/:repo_id/discussion/create`)

  ![image](https://user-images.githubusercontent.com/80395847/146191390-f76c6f09-74ff-4cd0-b9f1-d18d3954c9e5.png)

  ### Search Page (`/explore` - ‘Search’ tab)

  ![image](https://user-images.githubusercontent.com/80395847/146187401-4538240d-27d7-43ac-a431-0f09f227f31e.png)

  ### Repository Setting Page (`/repos/[:repo_id]` - ‘Setting’ tab) !!!

  ![image](https://user-images.githubusercontent.com/80395847/146189211-f6245584-c835-41af-ba99-ab5f0508c887.png)

  ### Place Detail Page (`/repos/[:repo_id]/place`) !!!

  ![image](https://user-images.githubusercontent.com/80395847/146190101-875a2450-67cf-43f4-bfc2-c91c94526a1b.png)

  ![image](https://user-images.githubusercontent.com/80395847/146189923-e205673e-3d11-4bc7-bfc4-62f96e376d54.png)

  ### Label Page (`/repos/[:repo_id]` - ‘Mine’ tab)

  ![image](https://user-images.githubusercontent.com/80395847/146190331-a292359d-2f7c-4fe7-af6a-b301313161a8.png)

  ### Notifications (`/notification`)
  ![image](https://user-images.githubusercontent.com/80395847/146192174-4a652c9e-a67f-44bf-a646-1804c90713b3.png)

  ### Feed (`/explore` - ‘Feed’ tab )
  ![image](https://user-images.githubusercontent.com/80395847/146203022-e09ab7d5-3758-46da-b9ce-d530a84afba3.png)


  ## Implementation Plan

  | Field             | Features                                                     | Difficulties | Sprint | Assignee             |
  | ----------------- | ------------------------------------------------------------ | ------------ | ------ | -------------------- |
  | **Main(Profile)** | Redirect to user’s main page when logged in                  | 3            | 2      | 송수빈,<br/> 이유나  |
  | _Note_            | FrontEnd : Profile(main, settings), Friends & BackEnd : /api/users/, /api/users/:username/friends |              |        |                      |
  | **Sign Up**       | Sign up                                                      | 2            | 2      | 김진영,<br/> 이유나  |
  | **Sign In**       | Sign in                                                      | 1            | 2      | 김도현,<br/> 송수빈  |
  | **Repository**    | Managing repository create, list, detail part                | 3            | 2      | 김도현,<br/> 김진영  |
  | _Note_            | FrontEnd : Repository page(create, list, detail, setting) & BackEnd : /api/repositories |              |        |                      |
  | **Post**          | Managing post create, list, detail part                      | 4            | 3      | 송수빈,<br/> 이유나  |
  | _Note_            | FrontEnd : Post page(create, list, detail) & BackEnd : /api/posts |              |        |                      |
  | **Photos**        | Uploading, saving, loading photos(optional: editing photo)   | 5            | 3      | 김도현,<br/> 김진영  |
  | _Note_            | FrontEnd : PhotoList, FocusedPhoto & BackEnd : /api/photos   |              |        |                      |
  | **Discussion**    | Managing discussion create, list detail part                 | 2            | 3      | 김진영,<br/> 이유나  |
  | _Note_            | FrontEnd : Detail page(create, list, detail) & BackEnd :/api/discussions |              |        |                      |
  | **Comment**       | Managing comment for both posts and discussions / Managing ‘Likes’ | 1            | 3      | 김도현,<br/> 송수빈  |
  | _Note_            | FrontEnd : Comment(create, list), Likes(do, undo, counts) & BackEnd : /api/comments/ |              |        |                      |
  | **Label**         | Creating labels and attaching labels to photos / Providing short flip comment for each photos | 5            | 4      | 김도현,<br/> 송수빈  |
  | _Note_            | FrontEnd : Label(list, detail), Place(list, detail) & BackEnd : /api/labels/mine, /api/labels/places |              |        |                      |
  | **Route**         | Using external map API / Providing drag&drop route editor for travel route / Route presentation **Challenging** | 5            | 4      | 김진영,<br/> 이유나  |
  | **Fork**          | Fork other repo’s route                                      | 2            | 4      | 김진영, <br/> 이유나 |
  | **Feed**          | Feed content                                                 | 4            | 5      | 송수빈, <br/> 이유나 |
  | **Search**        | ExploreTab for searching others’ posts and repositories      | 3            | 5      | 김진영,<br/>이유나   |
  | _Note_            | FrontEnd : ExploreTab, Search & BackEnd : /api/explore       |              |        |                      |
  | **Notification**  | Managing notifications                                       | 4            | 5      | 김도현, <br/> 김진영 |
  | _Note_            | FrontEnd : NoticeList(sending, approving) & BackEnd : /api/notifications |              |        |                      |
  | **Wrap-up**       | Design, Testing, Report, Presentation                        | -            | 1~5    |                      |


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