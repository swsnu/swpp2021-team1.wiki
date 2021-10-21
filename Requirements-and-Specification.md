**ReJourN - team1**

**Requirements and Specification Document**

**10/15/2021, version 1.0**


## Project Abstract

&nbsp;ReJourN is a **social networking service for travelling, which focuses on storing travel records in a highly customizable and collaborative way**. With ReJourN, users can upload and store their travel photos, comment on them, and categorize them with labels in a way that satisfies users. Also, they can share photos, discussions, and posts with other travel members, with a feature called ‘Repository’. It is also possible to fork travel routes from other repositories and use them as a base reference for planning a new route. Users can plan travel routes before journey, compare the planned route and actual route after journey, and record their route with posts corresponding to each place. Social networking is ReJourN’s another core feature: Users can follow/be followed by other users, and view their repositories and posts. This can give some sort of indirect experience to the viewer, even if they haven’t actually been to that place. They can also discover new posts/users through the ‘Explore’ feature, like any other social networking service. ReJourN focuses on storing travel memories and assets(photos, text, route). Meanwhile, it considers user experience important as well — the main motto of ReJourN is letting users to manage their data in their own way(Categorizing, commenting on photos, setting visibility range, etc.) while keeping the UI simple. --- _218 words_


## Document Revision History

Rev. 1.0 2021-10-15 - initial version


## Customer

&nbsp;ReJourN targets the customers who want to ‘ReJourney’ the shining moments of the journey. To be specific, our main customers will be,

1) Those who are looking for the SNS, specialized for sharing journey.

2) Those who want to plan, discuss, and recall the journey with their travel-mates in a sense of a travel group.

3) Those who are looking for the way to store and cherish the journey throughout their lifetime.


## Competitive Landscape

&nbsp;We investigated an existing travel social networking service ‘Worldee(https://www.worldee.com/)’ and compared it with the service we are planning to implement. Also, we thought about ways to supplement things that Worldee doesn’t cover enough. Our investigation is as follows:

#### Similarities of ‘Worldee’ with ‘ReJourN’

1. We can plan Iteneraries

   In Worldee, we can plan iteneraries, like ReJourN. The most impressive feature of Worldee is that a map shows up when we pick a location, and we can freely add pins to travel routes. However, we have to search for places and handle them in the order of travel route, so it’s inconvenient to change order of the contents, or edit them. In contrast, we pursue convenience and making it possible to see everything ‘at a glance’. So we’re planning to integrate Drag & Drop methods to plan routes.

2. We can view other people’s journeys

   In Worldee, we can see recommended contents in our feeds, such as popular trips, popular travellers, and new trips. Also, we can search with place keywords to find posts. This feature is similar to ReJourN’s ‘Explore’ feature. In addition, Worldee has social features like following/followers like ours. However, while Worldee focuses on the travel place itself, ReJourN considers social, emotional networking more important.

3. We can upload Posts

   In Worldee, a single post consists of ‘Overview’, ‘Itenerary’, and ‘Presentation’. In ‘Overview’, we can add long text, and pick a few(about 5~10) highlight photos to show. ‘Iteneraries’ are added like blog posts, per each travel date. ‘Overview’ is similar to our ‘Post’, but ours is unique in that we can add comments(descriptions) for each photo and we can view them by clicking on the photos, like flipping cards. Moreover, ReJourN’s UI has SNS-ish feelings, and we make sure users to have comfortable experience while viewing stuffs. In contrast, Worldee tends to include lots of information(e.g., long text, lots of photos) in its UI.

#### **Differences of ‘Worldee’ with ‘ReJourN’**

1. Worldee doesn't focus on functioning as SNS

   Worldee contains extremely many functions and the complexity of its website hierarchy is enormous. Therefore, users have to be prepared, and take their time to explore or post something to the site. It is the big obstacle for the users to freely access the website. Considering this fact, Worldee does not focus on functioning as SNS. Instead, it targets the customers who want to manage their travel in a systematic way.

2. Worldee doesn’t provide group repository

   Worldee doesn’t provide group repository, which means that the user can not plan or memorize their trip within a group. People usually go on a trip with their close friends. Using the group repository page of ReJourN, group members can edit their travel route together and make discussions on various topics regarding their journey. Moreover, they can share their posts within a repository and recall their trip together whenever they want.

3. Worldee doesn't provide methods for classify photos

   ReJourN provides several labels for the photos, so that the user can classify the photos by their needs. It boosts the secondary usage of the photos. Users can simply write or edit the comment of each photo any time they want. They can also create the new post in a form(post, diary, v-log, etc) that bestly captures their journey.

&nbsp;To summarize, existing websites that deal with traveling management mainly focuses on the travel site itself and the detailed information about the traveling. ReJourN mainly focuses on, \<SNS specialized for sharing the journey\>, \<emotionally ‘ReJourning’ one’s trip\>, and \<group repository for the group travelers\>. Thoughout our implementation, we will continuously keep these three main concepts and ReJourN will definitely be the most appropriate and touching place for the users to memorize their journey.

## User Stories

### 1. Storage for Travel Record

### Sign up <span style="color:#0080B0">[sprint 2]</span>
#### Actor
- A person who wants to start using the ReJourN service
#### Precondition
- The user should not be in a signed-in state.
#### Scenario
1. The actor enters the login page (`/login`)
2. The actor clicks on the 'Sign up' button on the main page. Then, a pop-up window promprting user info shows up.
3. The actor enters their email address, desired password, username, display name, and bio.
4. The actor clicks the 'Confirm' button. Then the user is alerted 'Welcome to ReJourN', and redirected to the main page. (`/[:user_name]`)
#### Exceptions
- The user tries to sign up with an existing email or username.
    - Alert 'Existing email', or 'Existing username'
#### Acceptance Test
- The user should be able to sign up without any error alert, and be redirected to the main page with 'Welcome to ReJourN!' alert.
### Sign in <span style="color:#0080B0">[sprint 2]</span>
#### Actor
- A person who wants sign in to ReJourN and take advantage of the service 
#### Precondition
- The user should have an available ReJourN account.
- The user should not be in a signed-in state.
#### Scenario
1. The user enters the login page (`/login`)
2. The user enters their email address and password in the fields.
3. The user hits 'Sign in', then the user is redirected to the main page(`/[:user_name]`)
#### Exceptions
- The entered email or password is wrong
    - Alert 'Email or password is wrong.'
#### Acceptance Test
- The user should be able to sign in without any error alert, and be redirected to the main page. In the main page, they should be able to see their profile info on the left sidebar.

### Upload travel photos <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to upload/share their photos to the repo

#### Precondition

- The user has to be signed in.
- The user has to be a member of the repository where they want to upload the photos to.

#### Scenario

1. The user enters the repository they want.
2. The user clicks the ‘Upload’ button placed in the upper-right side of the ‘Photos’ section.
3. File selector window pops up, and the user selects photos from their local storage. (The user can only select image files. *e.g.*, `.jpg`, `.png`, …
4. The uploaded images get added to the photos grid in the ‘Photos’ section.

#### Exceptions

- The image dimension is too big.
  - Automatically resize the image to maximum 960 pixels
- The file size is too big.
  - Limit single uploadable file size to 50MB

#### Acceptance test

 * to be added

### View an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to view a photo existing in a repo

#### Precondition

- The visibility of the repo should be set to ‘public’. If not, the user has to be a member of the repo.

#### Scenario

1. The user browses between existing photos by scrolling up and down in the ‘Photos’ section.
2. The user finds an interesting photo, and clicks on that photo to zoom it up.
3. Then the user enters the focus view — The background goes darker, and the selected photo is zoomed in and placed in the center. The user can view details of the photo at below — comment(description on photo), the uploader of the photo, date taken, date uploaded, place taken

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Edit a comment of an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to take a private note on an existing photo

#### Precondition

- The user has to be a member of the repo which contains the photo they want to comment on.

#### Scenario

1. The user clicks on the photo from the grid on the ‘repository page > Photos’ section, and enters the focus mode.
2. The user clicks on the existing comment in the details field.
3. The comment text changes into an input field. Then the user can edit the content of the comment.
4. The user hits the `Enter` key. Then the input field turns again into a plain text, containing the new version of the comment.

#### Exceptions

- There is no existing comment in the photo.
  - Instead of a comment, show a placeholder text(‘Add a comment…’) and make sure the user can add a comment in the same way via clicking on the placeholder.

#### Acceptance test

 * to be added

### Delete an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to delete an existing photo in the repo

#### Precondition

- The user has to be a member of the repo which contains the photo they want to delete.

#### Scenario

1. The user clicks on the photo, and enters the focus mode.
2. At the most bottom, there is a button reading ‘Delete.’ The user clicks on this button.
3. An alert — ‘Are you sure to delete this photo? Proceed / Cancel’ — pops up. The user clicks on ‘Proceed’.
4. The photo is deleted. Focus view is closed, and the photo disappears from the grid.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Delete multiple photos from the repo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to delete multiple photos

#### Precondition

- The user has to be a member of the repo.

#### Scenario

1. The user enters the repo they want.
2. The user right-clicks on one of the photos they want to delete.
3. A context menu appears, and the user selects 'Multiple Select' menu from it.
4. On selecting 'Multiple Select' menu, the user can select as many photos as they want. On clicking each photo, a blue interlace appears around the photo as a sign that it is selected.
5. When finished selecting, the user right-clicks again on one of the photos they've selected.
6. A context menu appears. The user selects 'Delete all' from the menu.
7. The selected photos are deleted, and they disappear from the photos section.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Assign a custom label to existing photos <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- An user who wants to privately categorize the travel photos for their purpose (The actor is trying to assign photos to label ‘A’)

#### Precondition

- The user has to be a member of the repo.
- There has to be an existing label ‘A.’

#### Scenario

1. The user enters the repository page.
2. From the ‘Labels’ section, the user navigates to the label they want to assign to the photos.
3. The user clicks on the `+` button inside the section of the label. Then, selection is activated for the photos in ‘Photos’ section.
4. The user clicks on the photos they want to assign the label. They can toggle selected/unselected state for each photo by clicking on the photo.
5. When finished selecting photos, the user again clicks on the `+` button.
6. The selected photos appear on the photo view section of the label.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Upload a post <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to organize their photos into a post and share their thoughts

#### Precondition

- There should be existing photos in the repo

#### Scenario

##### **Scenario 1**

1. The user clicks on the ‘POSTS’ tab.
2. The user clicks on the `+` button in the posts section. Then the user is redirected to post create page.
3. The user clicks on the `+` button in the ‘Journey’ field. then the user selects a journey(repository) they want to post about, from a dropdown menu. Then, photos in the repository show up in the ‘Photos’ field below.
4. The user inspects the photos and the labels(displayed in the right bottom side of each photo) of them, and decide which photos to include in the post. If the user wants to see the photo bigger: they right-click on the photo, a context menu appears, the user selects 'View image' from the context menu. Then the background goes dark and the image is shown in focus mode(as in viewing photos in the repo page). If the user clicks on the 'X' mark on the upper-right side of the photo, or clicks elsewhere than the photo area, focus mode is closed and the user is back to the post create page.
5. The user clicks on the checkbox placed on the upper right side on each photo. The user does this ‘selecting’ on all photos they want to include in the post.
6. The user types in some text they want to post, in the ‘Text’ input field.
7. The user clicks on the ‘Create’ button on the bottom. Then the user is redirected to the post page they just created.

##### **Scenario 2**

1. The user enters a repo.
2. The user right-clicks on a photo, and a context menu appears. The user selects 'Multiple Select' from the menu.
3. The user clicks on photos they want to select. Then each photo is interlaced with blue to denote that it is selected.
4. The user right-clicks on one of the photos they selected. A context menu appears. The user selects 'Create a post' from the menu.
5. The user is redirected to post create page. In the 'Photos' section, the photos that the user has selected is marked as selected --- The checkbox on these photos are already checked. If they want, they can add more photos via clicking on checkboxes on other photos.
6. Same as 6~7 from Scenario 1.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### View a post <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to view an existing post

#### Precondition

- The user should have permission to access the post (the post is public / the post is written by self / the user is a member of the repo the post is contained in)

#### Scenario

##### **Scenario 1 : Access a self-written post from the ‘POSTS’ tab**

1. The user clicks on the ‘POSTS’ tab.
2. The user clicks on the thumbnail photo of the post they want to view. Then the user is redirected to the post view page.

##### **Scenario 2 : Access a post from a repo page**

1. The user enters the repo page.
2. The user clicks on the thumbnail photo of the post, in the ‘Posts’ section. The user is redirected to the post view page.

#### Exceptions

- The user tries to access a post they have no access permission.
  - Show an alert: ‘You have no permission to view this post.’ and redirect to previous page

#### Acceptance test

 * to be added

### Add a label to a repo & set icon of label <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- An user who wants to add a personal label to a repo in order to categorize the photos, and set its icon

#### Precondition

- The user has to be a member of that repo.

#### Scenario

1. The user enters the repo.
2. The user clicks on the '+ New Label' link on the 'Labels' section.
3. A prompt shows up: 'Enter a new label name:', and the user inputs a new label name, and hits `Enter`.
4. The new label name is added beside existing labels at the Labels section. Also, new row for the label appears at the bottom of existing rows for other labels.
5. The user clicks on the label icon, and a file selector window pops up.
6. The user selects an icon image from their local storage, and uploads it.
7. The icon image is set to the image the user has selected.

#### Exceptions

- The icon image dimension is not a square.
  - Prompt the user to select only a square-shaped image.
- The icon image dimension is too big.
  - Limit the icon size to at most 256*256.

#### Acceptance test

 * to be added

### 2. Storage Management with Travel Mates

### Create Repository <span style="color:#0080B0">[sprint 2]</span>

#### Actors

- one member among the same group travelers

#### Precondition

- The member has to be a registered user and logged in

#### Scenario

1) User clicks on the “Fork” button of the post of other person on the post page.
2) User clicks on the “Create” button on the repository list page.
3) Repository create page contains collaborators, repository name, fork, route field.
4) User can search for the collaborators by name when clicking the + button on the ‘Collaborators’ field. When the user checks the user, the user is added to the repository.
5) If the user arrived this page by clicking on the fork button of the post of other person, the route field should be the forked route by default, and the fork field should specify the name of that repository. If the user arrived this page by clicking on the create button on the repositories page, all of the fields should be empty. User can search for the routes by repository name or places when clicking the + button on the ‘Fork’ field. When the user checks the route, the route is displayed on the ‘Route’ field.
6) There is a back create button and a create button. User goes to the repository-group page by clicking the create button. User goes to the previous page that he/she was used to be by clicking the back button.

#### Exceptions

1) The user does not fill in the repository name field.
2) No route is selected.

#### Acceptance Test

- Given the user has filled out all the required fields to create the repository. When the user clicks on the “create” button, the user is successfully redirected to the newly created repository page.

### Attach Place label to the Photo <span style="color:#B000B0">[sprint 4]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

1) User clicks on the + button of one places label.
2) All of the photos have empty circle on the right side. The user can check the photos to add to the corresponding label by clicking on the photos. After user choose all the photos, he/she clicks + button once again, and then the photos are successfully added to the place label.
3) User can register the new place label by clicking on the “new” button on the places field.

#### Exceptions

- The user does not check any photo.

#### Acceptance test

- Given the user has clicked + button after he/she has checked the photos. Then the user should see the newly added photos in the corresponding place label field.

### Invite Additional Group Member <span style="color:#0080B0">[sprint 2]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User clicks on the “invite” button on the Collaborators field on the repository-group page.
- User can search for the collaborators by name when clicking the + button on the ‘Collaborators’ field. When the user checks the user, the user is added to the repository.

#### Exceptions
- Concurrency issues: the other group member has already invited A just at the time when the user was trying to add A

#### Acceptance Test

- The invited user should be added to the repository members right after the “invite” button is clicked.

### See Repository Members Posts <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in.

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User clicks on one of the posts.
- The user is redirected to the post page.

#### Exceptions

 * to be added

#### Acceptance test

- The user should see the post detail page.

### Post Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

1) User clicks on the “Create” button on the discussion field on the repository-group page.
2) Discussion create page contains title, content field.
3) There is a back create button and a create button. User goes to the newly created discussion page by clicking the create button. User is redirected to the group page that he/she was used to be by clicking the back button.

#### Exceptions

- The user does not fill out all the required fields.

#### Acceptance test

- Given the user has filled out all the required fields to post the discussion. When the user clicks on the “create” button, the user is successfully redirected to the newly posted discussion page.

### Edit/Delete Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers. 
- The user is the author of the discussion.

##### Scenario

1) User clicks on the “Edit”/”Delete” button on the specific discussion page.
2) Edit: User sees the title and content field with the initial state of the original discussion. The outlook is just as same as the discussion create page. There is a back edit button and a confirm button. User goes to the edited discussion page by clicking the confirm button. User is redirected to the discussion page that he/she was used to be by clicking the back button.
3) Delete: User sees the alert message, “Are you sure? Your discussion will be deleted”. User goes to the discussion list page by clicking the confirm button.
   Exceptions: Edit - The user does not fill out all the required fields.
   Acceptance test: 
4) Edit: Given the user has filled out all the required fields to edit the discussion. When the user clicks on the “confirm” button, the user is successfully redirected to the edited discussion page. All the comments should remain without any change.
5) Delete: Given the user confirmed the alert message. The user is redirected to the discussion list page. The user should not see the discussion that has just been deleted.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Post Comments to the Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User fill in the input field of the new comment on the specific discussion page.
- User clicks on the “Post” button after writing some comment.

#### Exceptions

- The user does not fill out the comment input field.

#### Acceptance test

- Given the user has filled out the new comment field to post the comment. When the user clicks on the “Post” button, the user should see the comment added on the comment lists.

### Edit/Delete Comment <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers. 
- The user is the author of the comment.

#### Scenario

1) User clicks on the “Edit”/”Delete” button of the comment.
2) Edit: User sees the prompt for editing comment, with the initial content of the original comment. User clicks on the confirm button after changing some content and the comment is edited.
3) Delete: User clicks on the “Delete” button and the comment is simply deleted.
   Exceptions: Edit - The user does not fill out the comment input field.
   Acceptance test: 
4) Edit: Given the user has edited the content in prompt. When the user clicks on the “confirm” button, the user sees the discussion page again, with the edited comment.
5) Delete: Given the user clicked on the “Delete” button. The comment is immediatly deleted and the user should not see the comment.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### 3. Visualization and Treating the Travel Route

### Add New Place on Travel Route that Already Visited. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to add already visited places to their travel route.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is the group member of the repository.

#### Scenario

1. User clicks "History" button bottom right to the "Route" text.
2. Tab will changed to 'history tab'.
3. User clicks "Edit" button at the history tab.
4. The page with list of places pops up.
5. User types place's name what he/she wants to add in the search bar at the top.
6. Recommandation based on typed place name will be dropped down from search bar.
7. If user selects one of recommandation, the search bar is populated with the name of the place and drop down list will be rolled up.
8. User clicks "+" button next to search bar. If drop down list hadn't rolled up, drop down list will be rolled up.
9. New place that was in the search bar is added in the list with "time" input field.
10. User can write visited time on the input field if they want.
11. User shuts down the page and travel route will be modified.

#### Exception

- User clicks "+" button with invalid place name.
  - System alert 'Cannot find such place' and search bar cleared.

#### Acceptance test

 * to be added

### Add New Place on Travel Route that Want to Visit. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to add places where they want to visit on their travel route.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is the group member of the repository.

#### Scenario

1. User clicks "Plan" button next to the "History" button.
2. Tab will changed to 'plan tab'.
3. User clicks "Edit" button at the history tab.
4. The page with list of places pops up.
5. User types place's name what he/she wants to add in the search bar at the top.
6. Recommandation based on typed place name will be dropped down from search bar.
7. If user selects one of recommandation, the search bar is populated with the name of the place and drop down list will be rolled up.
8. User clicks "+" button next to search bar. If drop down list hadn't rolled up, drop down list will be rolled up.
9. New place that was in the search bar is added in the list with "time" input field.
10. User can write visited time on the input field if they want.
11. User shuts down the page and travel route will be modified.

#### Exception

- User clicks "+" button with invalid place name.
  - System alert 'Cannot find such place' and search bar cleared.

#### Acceptance test

 * to be added

### Edit New Place on Travel Route on Specific Tab. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to edit places in their travel route on history tab or plan tab.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is on the tab what he/she will wants to modify.
4. User is the group member of the repository.

#### Scenario

1. User clicks "Edit" button at the history tab.
2. The page with list of places pops up.
3. User can reorder places in the list with drag-drop.
4. User can delete places in the list by clicking "X" button next to the places.
5. User can modify visited time by writing another text in the time input field.
6. User shut down the page and travel route will be modified.

#### Exception

- Other user already modified path before the user complete modifying path.
  - System alert 'Travel route had been modified. Refresh the page please.' and route not be modified.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Fork Other Repository's Travel Route <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to go to travel by copying travel route from other's repository.

#### Precondition

1. User has logged in.
2. User is on the other's repository page that he/she want to copy.

#### Scenario

1. User clicks "History" or "Plan" tab depending on which path he/she want to copy.
2. User clicks "Fork" button below the "Route" text.
3. System redirects to repository create page.
4. The repository create page indicates at the top which repository's travel route user copied to.

#### Exception

- Owner of the repository delete the repository before clicking fork.
  - System alert 'Repository had been deleted." and redirect user to the user's profile page.
    Owner of the repository modified the travel route before clicking fork.
  - System alert 'Travel route had been modified. Please refresh the page." and doesn't redirect to other page.

#### Acceptance test

 * to be added

### Comparing Planned Travel Route and Real Travel Route <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to compare planned travel route and real travel route.

#### Precondition

1. User has logged in
2. User is at the repository of the travel he/she want.

#### Scenario

1. User clicks "Compare" tab next to the "Plan" button.
2. System indicates both routes from history tab and plan tab.
3. Plan tab's travel route will be indicates with black lines and history tab's travel route will be indicates with thick hazy lines.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Watching Classified Contents with Travel Routes of the Repository <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to looking back travel memories based on travel routes.

#### Precondition

1. User has logged in.
2. User is at the repository of the travel he/she want.

#### Scenario

1. User clicks history tab.
2. User can find travel route and representative photos of travel places float above the places.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Experience the Travel <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to recall memories of the journey what he/she went on.
- Those who want to experience someone else's journey.

#### Precondition

1. User has logged in.
2. User is at the repository of the journey he/she want to experience.

#### Scenario

1. User clicks "Journey" button next to the "Route" text.
2. System picks a few random pictures from each place on the travel route and sorts them in chronological order.
3. The page darkens and the first picture appears.
4. User can click on a picture to go to the next picture or click the "x" button in the upper right corner to exit "Journey" immediately.
5. If user clicks on a last picture, "Journey" exit and can see that he/she stays on the page before pressing the "Journey".

#### Exception

- The repository does not have travel route on "History".
  - "Journey" button has been disabled.

- The repository does not contain sufficient photos of each travel place.
  - "Journey" button has been disabled.

#### Acceptance test

 * to be added

### 4. Function as SNS

### Looking around feed while not logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- Not logged-in user who wants to take a look at feed

#### Precondition

- The user is not signed in.
- The user selected to pass the log-in page or enter into feed page directly.

#### Scenario

1. The user scrolls up and down, see the posts one by one.
2. The user can see posts that is public, was uploaded in recent 24 hours and have been gotten the most numerous likes.
3. In each post in the feed, the user can scroll left and right to see all photos with descriptions attached to the post.
4. The user can check how many likes the posts have been gotten below the photos.
5. When click the like button, the user sees an alert which asks for log-in. If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.
6. When click the post (photos or descriptions), the user can read all contents and comments.
7. When click the comment add space, the user sees an alert which asks for log-in. If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.
8. When click the profile photo above the post, the user moves into the profile page of the post uploader.
9. When click the repository name above the post, the user moves into the repository main page.

#### Exceptions

- There's no new posts anymore : user can just see the logo image and a warning message on the feed.

#### Acceptance test

 * to be added

### Looking around feed while logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to take a look at feed

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user scrolls up and down, see the posts one by one.
2. The user can see posts of friend's repositories and the user's repository.
3. If the user scrolls down enough to posts of friend's and the user's are over than The user can see posts that is public, was uploaded in recent 24 hours and have been gotten the most numerous likes.
4. In each post in the feed, the user can scroll left and right to see all photos with descriptions attached to the post.
5. The user can check how many likes the posts have been gotten below the photos.
6. When click the like button, the user leaves a 'like reaction' to the post.
7. When click the post (photos or descriptions), the page redirects to post detail page and the user can read all contents and comments.
8. When click the comment add space, the user can input comment texts.
9. When click + button after inputting comment texts, the comment is uploaded and the page refreshes automatically.
10. The user can also click the like button in the post detail page.
11. When click the profile photo above the post, the user moves into the profile page of the post uploader.
12. When click the repository name above the post, the user moves into the repository main page.

#### Exceptions

- There's no new posts anymore : user can just see the logo image and a warning message on the feed.

#### Acceptance test

 * to be added

### Searching while not logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- Not logged-in user who wants to search especial travel place/person/repository

#### Precondition

- The user is not signed in.

- The user selected to pass the log-in page or enter into feed page directly.

#### Scenario

1. The user clicks the 'search' tab and moves into the search page.
2. The user clicks the 'search bar' and a cursor appears in it.
3. While the user types something in the search bar, a drop list appears and show the predicted result divided into three parts: place/person/repository
4. If the user click one of the predicted result, than text in the search bar becomes completed.
5. If the user click the search button then the result shows up. The result lists are divided into three parts place/person/repository. If too many results exist, there is 'show more button'
6. The user can click the top of three parts so that fold the parts and unfold it.
7. The user can move into appropriate profile page or repository main page after clicking person/repository results.
8. If the user clicks place result, the text in the search bar changes into the place name and search tab just shows result of repositories about travels in that place.

- search results are all public contents.

#### Exceptions

There's no appropriate results: the search tab shows just empty each part: place (no results) / person (no results) / repository (no results)

#### Acceptance test

 * to be added

### Searching while logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor 

- Not logged-in user who wants to search especial travel place/person/repository

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user clicks the 'search' tab and moves into the search page.
2. The user clicks the 'search bar' and a cursor appears in it.
3. While the user types something in the search bar, a drop list appears and show the predicted result diveded into three parts: place/person/repository
4. The user can check one of checkboxs named 'search among friends', 'search among my repositories', 'search among all' next to the search bar. Each of checkboxs mean search range.
5. If the user click one of the predicted result, than text in the search bar becomes completed.
6. If the user click the search button then the result shows up. The result lists are divided into three parts place/person/repository. If too many results exist, there is 'show more button'
7. The user can click the top of three parts so that fold the parts and unfold it.
8. The user can move into appropriate profile page or repository main page after clicking person/repository results.
9. If the user clicks place result, the text in the search bar changes into the place name and search tab just shows result of repositories about travels in that place.

- search results are all public contents.

#### Exceptions

- There's no appropriate results: the search tab shows just empty each part: place (no results) / person (no results) / repository (no results)

#### Acceptance test

 * to be added

### Being friend with another user <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to be friend with another user

#### Precondition

- The user has to be signed in.
- Two users are not already friends.

#### Scenario

1. The user enters another user's profile page with clicking profile image or searching user name.
2. The user can see profiles on the left side of the page.
3. When click the 'add friend' button below the profiles, a notification is sended to that user.
4. If that user allows the message in the notification or friend page, two users become friends.

#### Exceptions

- That user declines the message: a notification lets the user know the friend ask was declined.

#### Acceptance test

- Given the user has clicked the 'add' button, the notification is sent to the friend and is seen at the notification field of the friend's main page.

### Checking my friends <span style="color:#0080B0">[sprint 2]</span>

#### Actor 

- User who wants to check the friends

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. The user clicks the 'friends' tab.
3. Then friends list show up.
4. The user can also search a friend among friends in the friend tab.

#### Exceptions

- No friend exists: list says 'no friend'

#### Acceptance test

 * to be added

### Unfriending <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to unfriend

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. The user clicks the 'friends' tab.
3. Then friends list show up.
4. The user can press 'unfriend' button on the right side of each friend item.
5. The user can also search a friend among friends in the friend tab.
6. Then the user can press 'unfriend' button on the right side of friend item shown up after searching.

#### Exceptions

- The friend is not a friend already: alert 'the friend is already unfriended' and then the page refreshes.

#### Acceptance test

- Given the user pressed 'unfriend' button, when the user clicks the 'friends' tab again, the unfriended friend is not shown in the list.

### Checking common repository with friend <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to check common repositories with a certain friend

#### Precondition

- The user has to be signed in.
- The user has to have a friend.

#### Scenario 1

1. The user enters the own profile page.
2. The user moves into the 'friend' tab.
3. The friend list shows number of common repositories between unfriend button and the friend name like '10 repositories'.
4. If the user clicks the text, a drop list with repositories rolls down.
5. If the user clicks one of the repositories, the user moves into the repository.

#### Scenario 2

1. The user searches the friend's name in the search tab.
2. The user clicks the friend and moves into the profile page.
3. The user can see repository list below the profile page (originally being friend button or notification box exists)
4. If the user clicks one of the repositories, the user moves into the repository.

#### Exceptions
  No common repository exists : shows '0 repository' and empty list and warning message.

#### Acceptance test

- When the user clicks the 'n repositories(n>0)', the repository list is shown, and each repository has to be actually comment among the two users.

### Checking another user's friends <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to check another user's friend list

#### Precondition

- The user has to be signed in.
- Another user has to allow to show the friend list.

#### Scenario

1. The user enters another user's profile page.
2. The user moves into 'friends' tab.
3. Another user's friend list without unfriend button shows up.
4. The user can see how many common repository the friend have.
5. If the user clicks the number of common repository, a drop list with repositories rolls down.
6. If the user clicks one of the repositories and it is not private, the user moves into the repository.

#### Exceptions

- Another user does not allow to show the friend list : shows empty list and warning message.
- The user clicks private repository : an alert shows up and says the repository is private.

#### Acceptance test

### Checking how popular a repository is <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to check how popular a repository is

#### Precondition

- The user has to be signed in.
- The repository allows to see the statistics

#### Scenario

1. The user enters the repository he/she wants by searching or repository tab.
2. The user can see statistics including total number of likes in the repository / total number of comments in the repository / number of forks of the repository on the bottom of the repository main page.

#### Exceptions

The repository does not allow to see the statistics : the statistics part in the page just not appears

#### Acceptance test

 * to be added

### Making a post with the travel route <span style="color:#B000B0">[sprint 4]</span>

#### Actor 

- User who wants to upload/share travel route in the own repository

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters a own repository main page.
2. The user clicks the ‘upload as post’ button placed in the right side of the route.
3. Then the page redirects to post create page with route component.
4. The user can select to post planned route / real travel route / comparing two route in that page.
5. The user can write a text below the route.
6. If the user click create button, then a post containing the travel route is uploaded.
7. If the user click back button, the page redirects to the repository main page.

#### Exceptions

- The route changes while writing the post and then the create button is clicked : alert 'the route has been changed' appears and refresh with newly changed route and original text.

#### Acceptance test

 * to be added

### Seeing a travel route post in the feed <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to see a travel route post in the feed

#### Precondition

- The user doesn't have to be signed in.
- The travel route post is public or opened to friends.

#### Scenario

1. The user enters the feed page and find a travel route post among posts.
2. The user can check how many likes the posts have been gotten below the photos.
3. When click the like button, the user sees an alert which asks for log-in if not logged-in. (If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.) The user leaves like reaction to the post if logged-in.
4. When click the post (route), the user can read all contents and comments.
5. When click the comment add space, the user sees log-in an alert which asks for log-in if not logged-in. (If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.) The user can input comment and add a comment with 'leave a comment' button if logged-in.
6. When click the representative photos of each location in the route, the photo becomes larger, and then if the user clicks the other part, the photo changes back.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Checking my notifications <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to check his/her notifications.

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. There is a notification list below the profile part.
3. If the user click the top of notification list then it pops up bigger in the page and the if the user clicks outside of the notification list, the list changes back.
4. The notification shows likes / comments / friend ask / fork / new posts in the own repository. They are shown as grouped with post / repository if possible.
5. If the user click the notification, the user moves into corresponding appropriate page among post page, repository main page, friends tab.

#### Exceptions

- A notification does not exist anymore when clicked : alert "the notification does not exist anymore" and the page refreshes.

#### Acceptance test

 * to be added

## User Interface Requirements

- [PDF(Individual pages)](https://www.dropbox.com/s/0sd7c1ikz12tjna/ReJourN-desktop.pdf?dl=0)
- [Full version with arrows](# Requirements and Specification
**ReJourN - team1**

**Requirements and Specification Document**

**10/15/2021, version 1.0**


## Project Abstract

&nbsp;ReJourN is a **social networking service for travelling, which focuses on storing travel records in a highly customizable and collaborative way**. With ReJourN, users can upload and store their travel photos, comment on them, and categorize them with labels in a way that satisfies users. Also, they can share photos, discussions, and posts with other travel members, with a feature called ‘Repository’. It is also possible to fork travel routes from other repositories and use them as a base reference for planning a new route. Users can plan travel routes before journey, compare the planned route and actual route after journey, and record their route with posts corresponding to each place. Social networking is ReJourN’s another core feature: Users can follow/be followed by other users, and view their repositories and posts. This can give some sort of indirect experience to the viewer, even if they haven’t actually been to that place. They can also discover new posts/users through the ‘Explore’ feature, like any other social networking service. ReJourN focuses on storing travel memories and assets(photos, text, route). Meanwhile, it considers user experience important as well — the main motto of ReJourN is letting users to manage their data in their own way(Categorizing, commenting on photos, setting visibility range, etc.) while keeping the UI simple. --- _218 words_


## Document Revision History

Rev. 1.0 2021-10-15 - initial version


## Customer

&nbsp;ReJourN targets the customers who want to ‘ReJourney’ the shining moments of the journey. To be specific, our main customers will be,

1) Those who are looking for the SNS, specialized for sharing journey.

2) Those who want to plan, discuss, and recall the journey with their travel-mates in a sense of a travel group.

3) Those who are looking for the way to store and cherish the journey throughout their lifetime.


## Competitive Landscape

&nbsp;We investigated an existing travel social networking service ‘Worldee(https://www.worldee.com/)’ and compared it with the service we are planning to implement. Also, we thought about ways to supplement things that Worldee doesn’t cover enough. Our investigation is as follows:

#### Similarities of ‘Worldee’ with ‘ReJourN’

1. We can plan Iteneraries

   In Worldee, we can plan iteneraries, like ReJourN. The most impressive feature of Worldee is that a map shows up when we pick a location, and we can freely add pins to travel routes. However, we have to search for places and handle them in the order of travel route, so it’s inconvenient to change order of the contents, or edit them. In contrast, we pursue convenience and making it possible to see everything ‘at a glance’. So we’re planning to integrate Drag & Drop methods to plan routes.

2. We can view other people’s journeys

   In Worldee, we can see recommended contents in our feeds, such as popular trips, popular travellers, and new trips. Also, we can search with place keywords to find posts. This feature is similar to ReJourN’s ‘Explore’ feature. In addition, Worldee has social features like following/followers like ours. However, while Worldee focuses on the travel place itself, ReJourN considers social, emotional networking more important.

3. We can upload Posts

   In Worldee, a single post consists of ‘Overview’, ‘Itenerary’, and ‘Presentation’. In ‘Overview’, we can add long text, and pick a few(about 5~10) highlight photos to show. ‘Iteneraries’ are added like blog posts, per each travel date. ‘Overview’ is similar to our ‘Post’, but ours is unique in that we can add comments(descriptions) for each photo and we can view them by clicking on the photos, like flipping cards. Moreover, ReJourN’s UI has SNS-ish feelings, and we make sure users to have comfortable experience while viewing stuffs. In contrast, Worldee tends to include lots of information(e.g., long text, lots of photos) in its UI.

#### **Differences of ‘Worldee’ with ‘ReJourN’**

1. Worldee doesn't focus on functioning as SNS

   Worldee contains extremely many functions and the complexity of its website hierarchy is enormous. Therefore, users have to be prepared, and take their time to explore or post something to the site. It is the big obstacle for the users to freely access the website. Considering this fact, Worldee does not focus on functioning as SNS. Instead, it targets the customers who want to manage their travel in a systematic way.

2. Worldee doesn’t provide group repository

   Worldee doesn’t provide group repository, which means that the user can not plan or memorize their trip within a group. People usually go on a trip with their close friends. Using the group repository page of ReJourN, group members can edit their travel route together and make discussions on various topics regarding their journey. Moreover, they can share their posts within a repository and recall their trip together whenever they want.

3. Worldee doesn't provide methods for classify photos

   ReJourN provides several labels for the photos, so that the user can classify the photos by their needs. It boosts the secondary usage of the photos. Users can simply write or edit the comment of each photo any time they want. They can also create the new post in a form(post, diary, v-log, etc) that bestly captures their journey.

&nbsp;To summarize, existing websites that deal with traveling management mainly focuses on the travel site itself and the detailed information about the traveling. ReJourN mainly focuses on, \<SNS specialized for sharing the journey\>, \<emotionally ‘ReJourning’ one’s trip\>, and \<group repository for the group travelers\>. Thoughout our implementation, we will continuously keep these three main concepts and ReJourN will definitely be the most appropriate and touching place for the users to memorize their journey.

## User Stories

### 1. Storage for Travel Record

### Sign up <span style="color:#0080B0">[sprint 2]</span>
#### Actor
- A person who wants to start using the ReJourN service
#### Precondition
- The user should not be in a signed-in state.
#### Scenario
1. The actor enters the login page (`/login`)
2. The actor clicks on the 'Sign up' button on the main page. Then, a pop-up window promprting user info shows up.
3. The actor enters their email address, desired password, username, display name, and bio.
4. The actor clicks the 'Confirm' button. Then the user is alerted 'Welcome to ReJourN', and redirected to the main page. (`/[:user_name]`)
#### Exceptions
- The user tries to sign up with an existing email or username.
    - Alert 'Existing email', or 'Existing username'
#### Acceptance Test
- The user should be able to sign up without any error alert, and be redirected to the main page with 'Welcome to ReJourN!' alert.
### Sign in <span style="color:#0080B0">[sprint 2]</span>
#### Actor
- A person who wants sign in to ReJourN and take advantage of the service 
#### Precondition
- The user should have an available ReJourN account.
- The user should not be in a signed-in state.
#### Scenario
1. The user enters the login page (`/login`)
2. The user enters their email address and password in the fields.
3. The user hits 'Sign in', then the user is redirected to the main page(`/[:user_name]`)
#### Exceptions
- The entered email or password is wrong
    - Alert 'Email or password is wrong.'
#### Acceptance Test
- The user should be able to sign in without any error alert, and be redirected to the main page. In the main page, they should be able to see their profile info on the left sidebar.

### Upload travel photos <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to upload/share their photos to the repo

#### Precondition

- The user has to be signed in.
- The user has to be a member of the repository where they want to upload the photos to.

#### Scenario

1. The user enters the repository they want.
2. The user clicks the ‘Upload’ button placed in the upper-right side of the ‘Photos’ section.
3. File selector window pops up, and the user selects photos from their local storage. (The user can only select image files. *e.g.*, `.jpg`, `.png`, …
4. The uploaded images get added to the photos grid in the ‘Photos’ section.

#### Exceptions

- The image dimension is too big.
  - Automatically resize the image to maximum 960 pixels
- The file size is too big.
  - Limit single uploadable file size to 50MB

#### Acceptance test

 * to be added

### View an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to view a photo existing in a repo

#### Precondition

- The visibility of the repo should be set to ‘public’. If not, the user has to be a member of the repo.

#### Scenario

1. The user browses between existing photos by scrolling up and down in the ‘Photos’ section.
2. The user finds an interesting photo, and clicks on that photo to zoom it up.
3. Then the user enters the focus view — The background goes darker, and the selected photo is zoomed in and placed in the center. The user can view details of the photo at below — comment(description on photo), the uploader of the photo, date taken, date uploaded, place taken

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Edit a comment of an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to take a private note on an existing photo

#### Precondition

- The user has to be a member of the repo which contains the photo they want to comment on.

#### Scenario

1. The user clicks on the photo from the grid on the ‘repository page > Photos’ section, and enters the focus mode.
2. The user clicks on the existing comment in the details field.
3. The comment text changes into an input field. Then the user can edit the content of the comment.
4. The user hits the `Enter` key. Then the input field turns again into a plain text, containing the new version of the comment.

#### Exceptions

- There is no existing comment in the photo.
  - Instead of a comment, show a placeholder text(‘Add a comment…’) and make sure the user can add a comment in the same way via clicking on the placeholder.

#### Acceptance test

 * to be added

### Delete an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to delete an existing photo in the repo

#### Precondition

- The user has to be a member of the repo which contains the photo they want to delete.

#### Scenario

1. The user clicks on the photo, and enters the focus mode.
2. At the most bottom, there is a button reading ‘Delete.’ The user clicks on this button.
3. An alert — ‘Are you sure to delete this photo? Proceed / Cancel’ — pops up. The user clicks on ‘Proceed’.
4. The photo is deleted. Focus view is closed, and the photo disappears from the grid.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Delete multiple photos from the repo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to delete multiple photos

#### Precondition

- The user has to be a member of the repo.

#### Scenario

1. The user enters the repo they want.
2. The user right-clicks on one of the photos they want to delete.
3. A context menu appears, and the user selects 'Multiple Select' menu from it.
4. On selecting 'Multiple Select' menu, the user can select as many photos as they want. On clicking each photo, a blue interlace appears around the photo as a sign that it is selected.
5. When finished selecting, the user right-clicks again on one of the photos they've selected.
6. A context menu appears. The user selects 'Delete all' from the menu.
7. The selected photos are deleted, and they disappear from the photos section.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Assign a custom label to existing photos <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- An user who wants to privately categorize the travel photos for their purpose (The actor is trying to assign photos to label ‘A’)

#### Precondition

- The user has to be a member of the repo.
- There has to be an existing label ‘A.’

#### Scenario

1. The user enters the repository page.
2. From the ‘Labels’ section, the user navigates to the label they want to assign to the photos.
3. The user clicks on the `+` button inside the section of the label. Then, selection is activated for the photos in ‘Photos’ section.
4. The user clicks on the photos they want to assign the label. They can toggle selected/unselected state for each photo by clicking on the photo.
5. When finished selecting photos, the user again clicks on the `+` button.
6. The selected photos appear on the photo view section of the label.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Upload a post <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to organize their photos into a post and share their thoughts

#### Precondition

- There should be existing photos in the repo

#### Scenario

##### **Scenario 1**

1. The user clicks on the ‘POSTS’ tab.
2. The user clicks on the `+` button in the posts section. Then the user is redirected to post create page.
3. The user clicks on the `+` button in the ‘Journey’ field. then the user selects a journey(repository) they want to post about, from a dropdown menu. Then, photos in the repository show up in the ‘Photos’ field below.
4. The user inspects the photos and the labels(displayed in the right bottom side of each photo) of them, and decide which photos to include in the post. If the user wants to see the photo bigger: they right-click on the photo, a context menu appears, the user selects 'View image' from the context menu. Then the background goes dark and the image is shown in focus mode(as in viewing photos in the repo page). If the user clicks on the 'X' mark on the upper-right side of the photo, or clicks elsewhere than the photo area, focus mode is closed and the user is back to the post create page.
5. The user clicks on the checkbox placed on the upper right side on each photo. The user does this ‘selecting’ on all photos they want to include in the post.
6. The user types in some text they want to post, in the ‘Text’ input field.
7. The user clicks on the ‘Create’ button on the bottom. Then the user is redirected to the post page they just created.

##### **Scenario 2**

1. The user enters a repo.
2. The user right-clicks on a photo, and a context menu appears. The user selects 'Multiple Select' from the menu.
3. The user clicks on photos they want to select. Then each photo is interlaced with blue to denote that it is selected.
4. The user right-clicks on one of the photos they selected. A context menu appears. The user selects 'Create a post' from the menu.
5. The user is redirected to post create page. In the 'Photos' section, the photos that the user has selected is marked as selected --- The checkbox on these photos are already checked. If they want, they can add more photos via clicking on checkboxes on other photos.
6. Same as 6~7 from Scenario 1.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### View a post <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to view an existing post

#### Precondition

- The user should have permission to access the post (the post is public / the post is written by self / the user is a member of the repo the post is contained in)

#### Scenario

##### **Scenario 1 : Access a self-written post from the ‘POSTS’ tab**

1. The user clicks on the ‘POSTS’ tab.
2. The user clicks on the thumbnail photo of the post they want to view. Then the user is redirected to the post view page.

##### **Scenario 2 : Access a post from a repo page**

1. The user enters the repo page.
2. The user clicks on the thumbnail photo of the post, in the ‘Posts’ section. The user is redirected to the post view page.

#### Exceptions

- The user tries to access a post they have no access permission.
  - Show an alert: ‘You have no permission to view this post.’ and redirect to previous page

#### Acceptance test

 * to be added

### Add a label to a repo & set icon of label <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- An user who wants to add a personal label to a repo in order to categorize the photos, and set its icon

#### Precondition

- The user has to be a member of that repo.

#### Scenario

1. The user enters the repo.
2. The user clicks on the '+ New Label' link on the 'Labels' section.
3. A prompt shows up: 'Enter a new label name:', and the user inputs a new label name, and hits `Enter`.
4. The new label name is added beside existing labels at the Labels section. Also, new row for the label appears at the bottom of existing rows for other labels.
5. The user clicks on the label icon, and a file selector window pops up.
6. The user selects an icon image from their local storage, and uploads it.
7. The icon image is set to the image the user has selected.

#### Exceptions

- The icon image dimension is not a square.
  - Prompt the user to select only a square-shaped image.
- The icon image dimension is too big.
  - Limit the icon size to at most 256*256.

#### Acceptance test

 * to be added

### 2. Storage Management with Travel Mates

### Create Repository <span style="color:#0080B0">[sprint 2]</span>

#### Actors

- one member among the same group travelers

#### Precondition

- The member has to be a registered user and logged in

#### Scenario

1) User clicks on the “Fork” button of the post of other person on the post page.
2) User clicks on the “Create” button on the repository list page.
3) Repository create page contains collaborators, repository name, fork, route field.
4) User can search for the collaborators by name when clicking the + button on the ‘Collaborators’ field. When the user checks the user, the user is added to the repository.
5) If the user arrived this page by clicking on the fork button of the post of other person, the route field should be the forked route by default, and the fork field should specify the name of that repository. If the user arrived this page by clicking on the create button on the repositories page, all of the fields should be empty. User can search for the routes by repository name or places when clicking the + button on the ‘Fork’ field. When the user checks the route, the route is displayed on the ‘Route’ field.
6) There is a back create button and a create button. User goes to the repository-group page by clicking the create button. User goes to the previous page that he/she was used to be by clicking the back button.

#### Exceptions

1) The user does not fill in the repository name field.
2) No route is selected.

#### Acceptance Test

- Given the user has filled out all the required fields to create the repository. When the user clicks on the “create” button, the user is successfully redirected to the newly created repository page.

### Attach Place label to the Photo <span style="color:#B000B0">[sprint 4]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

1) User clicks on the + button of one places label.
2) All of the photos have empty circle on the right side. The user can check the photos to add to the corresponding label by clicking on the photos. After user choose all the photos, he/she clicks + button once again, and then the photos are successfully added to the place label.
3) User can register the new place label by clicking on the “new” button on the places field.

#### Exceptions

- The user does not check any photo.

#### Acceptance test

- Given the user has clicked + button after he/she has checked the photos. Then the user should see the newly added photos in the corresponding place label field.

### Invite Additional Group Member <span style="color:#0080B0">[sprint 2]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User clicks on the “invite” button on the Collaborators field on the repository-group page.
- User can search for the collaborators by name when clicking the + button on the ‘Collaborators’ field. When the user checks the user, the user is added to the repository.

#### Exceptions
- Concurrency issues: the other group member has already invited A just at the time when the user was trying to add A

#### Acceptance Test

- The invited user should be added to the repository members right after the “invite” button is clicked.

### See Repository Members Posts <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in.

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User clicks on one of the posts.
- The user is redirected to the post page.

#### Exceptions

 * to be added

#### Acceptance test

- The user should see the post detail page.

### Post Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

1) User clicks on the “Create” button on the discussion field on the repository-group page.
2) Discussion create page contains title, content field.
3) There is a back create button and a create button. User goes to the newly created discussion page by clicking the create button. User is redirected to the group page that he/she was used to be by clicking the back button.

#### Exceptions

- The user does not fill out all the required fields.

#### Acceptance test

- Given the user has filled out all the required fields to post the discussion. When the user clicks on the “create” button, the user is successfully redirected to the newly posted discussion page.

### Edit/Delete Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers. 
- The user is the author of the discussion.

##### Scenario

1) User clicks on the “Edit”/”Delete” button on the specific discussion page.
2) Edit: User sees the title and content field with the initial state of the original discussion. The outlook is just as same as the discussion create page. There is a back edit button and a confirm button. User goes to the edited discussion page by clicking the confirm button. User is redirected to the discussion page that he/she was used to be by clicking the back button.
3) Delete: User sees the alert message, “Are you sure? Your discussion will be deleted”. User goes to the discussion list page by clicking the confirm button.
   Exceptions: Edit - The user does not fill out all the required fields.
   Acceptance test: 
4) Edit: Given the user has filled out all the required fields to edit the discussion. When the user clicks on the “confirm” button, the user is successfully redirected to the edited discussion page. All the comments should remain without any change.
5) Delete: Given the user confirmed the alert message. The user is redirected to the discussion list page. The user should not see the discussion that has just been deleted.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Post Comments to the Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User fill in the input field of the new comment on the specific discussion page.
- User clicks on the “Post” button after writing some comment.

#### Exceptions

- The user does not fill out the comment input field.

#### Acceptance test

- Given the user has filled out the new comment field to post the comment. When the user clicks on the “Post” button, the user should see the comment added on the comment lists.

### Edit/Delete Comment <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers. 
- The user is the author of the comment.

#### Scenario

1) User clicks on the “Edit”/”Delete” button of the comment.
2) Edit: User sees the prompt for editing comment, with the initial content of the original comment. User clicks on the confirm button after changing some content and the comment is edited.
3) Delete: User clicks on the “Delete” button and the comment is simply deleted.
   Exceptions: Edit - The user does not fill out the comment input field.
   Acceptance test: 
4) Edit: Given the user has edited the content in prompt. When the user clicks on the “confirm” button, the user sees the discussion page again, with the edited comment.
5) Delete: Given the user clicked on the “Delete” button. The comment is immediatly deleted and the user should not see the comment.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### 3. Visualization and Treating the Travel Route

### Add New Place on Travel Route that Already Visited. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to add already visited places to their travel route.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is the group member of the repository.

#### Scenario

1. User clicks "History" button bottom right to the "Route" text.
2. Tab will changed to 'history tab'.
3. User clicks "Edit" button at the history tab.
4. The page with list of places pops up.
5. User types place's name what he/she wants to add in the search bar at the top.
6. Recommandation based on typed place name will be dropped down from search bar.
7. If user selects one of recommandation, the search bar is populated with the name of the place and drop down list will be rolled up.
8. User clicks "+" button next to search bar. If drop down list hadn't rolled up, drop down list will be rolled up.
9. New place that was in the search bar is added in the list with "time" input field.
10. User can write visited time on the input field if they want.
11. User shuts down the page and travel route will be modified.

#### Exception

- User clicks "+" button with invalid place name.
  - System alert 'Cannot find such place' and search bar cleared.

#### Acceptance test

 * to be added

### Add New Place on Travel Route that Want to Visit. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to add places where they want to visit on their travel route.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is the group member of the repository.

#### Scenario

1. User clicks "Plan" button next to the "History" button.
2. Tab will changed to 'plan tab'.
3. User clicks "Edit" button at the history tab.
4. The page with list of places pops up.
5. User types place's name what he/she wants to add in the search bar at the top.
6. Recommandation based on typed place name will be dropped down from search bar.
7. If user selects one of recommandation, the search bar is populated with the name of the place and drop down list will be rolled up.
8. User clicks "+" button next to search bar. If drop down list hadn't rolled up, drop down list will be rolled up.
9. New place that was in the search bar is added in the list with "time" input field.
10. User can write visited time on the input field if they want.
11. User shuts down the page and travel route will be modified.

#### Exception

- User clicks "+" button with invalid place name.
  - System alert 'Cannot find such place' and search bar cleared.

#### Acceptance test

 * to be added

### Edit New Place on Travel Route on Specific Tab. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to edit places in their travel route on history tab or plan tab.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is on the tab what he/she will wants to modify.
4. User is the group member of the repository.

#### Scenario

1. User clicks "Edit" button at the history tab.
2. The page with list of places pops up.
3. User can reorder places in the list with drag-drop.
4. User can delete places in the list by clicking "X" button next to the places.
5. User can modify visited time by writing another text in the time input field.
6. User shut down the page and travel route will be modified.

#### Exception

- Other user already modified path before the user complete modifying path.
  - System alert 'Travel route had been modified. Refresh the page please.' and route not be modified.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Fork Other Repository's Travel Route <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to go to travel by copying travel route from other's repository.

#### Precondition

1. User has logged in.
2. User is on the other's repository page that he/she want to copy.

#### Scenario

1. User clicks "History" or "Plan" tab depending on which path he/she want to copy.
2. User clicks "Fork" button below the "Route" text.
3. System redirects to repository create page.
4. The repository create page indicates at the top which repository's travel route user copied to.

#### Exception

- Owner of the repository delete the repository before clicking fork.
  - System alert 'Repository had been deleted." and redirect user to the user's profile page.
    Owner of the repository modified the travel route before clicking fork.
  - System alert 'Travel route had been modified. Please refresh the page." and doesn't redirect to other page.

#### Acceptance test

 * to be added

### Comparing Planned Travel Route and Real Travel Route <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to compare planned travel route and real travel route.

#### Precondition

1. User has logged in
2. User is at the repository of the travel he/she want.

#### Scenario

1. User clicks "Compare" tab next to the "Plan" button.
2. System indicates both routes from history tab and plan tab.
3. Plan tab's travel route will be indicates with black lines and history tab's travel route will be indicates with thick hazy lines.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Watching Classified Contents with Travel Routes of the Repository <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to looking back travel memories based on travel routes.

#### Precondition

1. User has logged in.
2. User is at the repository of the travel he/she want.

#### Scenario

1. User clicks history tab.
2. User can find travel route and representative photos of travel places float above the places.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Experience the Travel <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to recall memories of the journey what he/she went on.
- Those who want to experience someone else's journey.

#### Precondition

1. User has logged in.
2. User is at the repository of the journey he/she want to experience.

#### Scenario

1. User clicks "Journey" button next to the "Route" text.
2. System picks a few random pictures from each place on the travel route and sorts them in chronological order.
3. The page darkens and the first picture appears.
4. User can click on a picture to go to the next picture or click the "x" button in the upper right corner to exit "Journey" immediately.
5. If user clicks on a last picture, "Journey" exit and can see that he/she stays on the page before pressing the "Journey".

#### Exception

- The repository does not have travel route on "History".
  - "Journey" button has been disabled.

- The repository does not contain sufficient photos of each travel place.
  - "Journey" button has been disabled.

#### Acceptance test

 * to be added

### 4. Function as SNS

### Looking around feed while not logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- Not logged-in user who wants to take a look at feed

#### Precondition

- The user is not signed in.
- The user selected to pass the log-in page or enter into feed page directly.

#### Scenario

1. The user scrolls up and down, see the posts one by one.
2. The user can see posts that is public, was uploaded in recent 24 hours and have been gotten the most numerous likes.
3. In each post in the feed, the user can scroll left and right to see all photos with descriptions attached to the post.
4. The user can check how many likes the posts have been gotten below the photos.
5. When click the like button, the user sees an alert which asks for log-in. If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.
6. When click the post (photos or descriptions), the user can read all contents and comments.
7. When click the comment add space, the user sees an alert which asks for log-in. If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.
8. When click the profile photo above the post, the user moves into the profile page of the post uploader.
9. When click the repository name above the post, the user moves into the repository main page.

#### Exceptions

- There's no new posts anymore : user can just see the logo image and a warning message on the feed.

#### Acceptance test

 * to be added

### Looking around feed while logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to take a look at feed

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user scrolls up and down, see the posts one by one.
2. The user can see posts of friend's repositories and the user's repository.
3. If the user scrolls down enough to posts of friend's and the user's are over than The user can see posts that is public, was uploaded in recent 24 hours and have been gotten the most numerous likes.
4. In each post in the feed, the user can scroll left and right to see all photos with descriptions attached to the post.
5. The user can check how many likes the posts have been gotten below the photos.
6. When click the like button, the user leaves a 'like reaction' to the post.
7. When click the post (photos or descriptions), the page redirects to post detail page and the user can read all contents and comments.
8. When click the comment add space, the user can input comment texts.
9. When click + button after inputting comment texts, the comment is uploaded and the page refreshes automatically.
10. The user can also click the like button in the post detail page.
11. When click the profile photo above the post, the user moves into the profile page of the post uploader.
12. When click the repository name above the post, the user moves into the repository main page.

#### Exceptions

- There's no new posts anymore : user can just see the logo image and a warning message on the feed.

#### Acceptance test

 * to be added

### Searching while not logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- Not logged-in user who wants to search especial travel place/person/repository

#### Precondition

- The user is not signed in.

- The user selected to pass the log-in page or enter into feed page directly.

#### Scenario

1. The user clicks the 'search' tab and moves into the search page.
2. The user clicks the 'search bar' and a cursor appears in it.
3. While the user types something in the search bar, a drop list appears and show the predicted result divided into three parts: place/person/repository
4. If the user click one of the predicted result, than text in the search bar becomes completed.
5. If the user click the search button then the result shows up. The result lists are divided into three parts place/person/repository. If too many results exist, there is 'show more button'
6. The user can click the top of three parts so that fold the parts and unfold it.
7. The user can move into appropriate profile page or repository main page after clicking person/repository results.
8. If the user clicks place result, the text in the search bar changes into the place name and search tab just shows result of repositories about travels in that place.

- search results are all public contents.

#### Exceptions

There's no appropriate results: the search tab shows just empty each part: place (no results) / person (no results) / repository (no results)

#### Acceptance test

 * to be added

### Searching while logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor 

- Not logged-in user who wants to search especial travel place/person/repository

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user clicks the 'search' tab and moves into the search page.
2. The user clicks the 'search bar' and a cursor appears in it.
3. While the user types something in the search bar, a drop list appears and show the predicted result diveded into three parts: place/person/repository
4. The user can check one of checkboxs named 'search among friends', 'search among my repositories', 'search among all' next to the search bar. Each of checkboxs mean search range.
5. If the user click one of the predicted result, than text in the search bar becomes completed.
6. If the user click the search button then the result shows up. The result lists are divided into three parts place/person/repository. If too many results exist, there is 'show more button'
7. The user can click the top of three parts so that fold the parts and unfold it.
8. The user can move into appropriate profile page or repository main page after clicking person/repository results.
9. If the user clicks place result, the text in the search bar changes into the place name and search tab just shows result of repositories about travels in that place.

- search results are all public contents.

#### Exceptions

- There's no appropriate results: the search tab shows just empty each part: place (no results) / person (no results) / repository (no results)

#### Acceptance test

 * to be added

### Being friend with another user <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to be friend with another user

#### Precondition

- The user has to be signed in.
- Two users are not already friends.

#### Scenario

1. The user enters another user's profile page with clicking profile image or searching user name.
2. The user can see profiles on the left side of the page.
3. When click the 'add friend' button below the profiles, a notification is sended to that user.
4. If that user allows the message in the notification or friend page, two users become friends.

#### Exceptions

- That user declines the message: a notification lets the user know the friend ask was declined.

#### Acceptance test

- Given the user has clicked the 'add' button, the notification is sent to the friend and is seen at the notification field of the friend's main page.

### Checking my friends <span style="color:#0080B0">[sprint 2]</span>

#### Actor 

- User who wants to check the friends

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. The user clicks the 'friends' tab.
3. Then friends list show up.
4. The user can also search a friend among friends in the friend tab.

#### Exceptions

- No friend exists: list says 'no friend'

#### Acceptance test

 * to be added

### Unfriending <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to unfriend

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. The user clicks the 'friends' tab.
3. Then friends list show up.
4. The user can press 'unfriend' button on the right side of each friend item.
5. The user can also search a friend among friends in the friend tab.
6. Then the user can press 'unfriend' button on the right side of friend item shown up after searching.

#### Exceptions

- The friend is not a friend already: alert 'the friend is already unfriended' and then the page refreshes.

#### Acceptance test

- Given the user pressed 'unfriend' button, when the user clicks the 'friends' tab again, the unfriended friend is not shown in the list.

### Checking common repository with friend <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to check common repositories with a certain friend

#### Precondition

- The user has to be signed in.
- The user has to have a friend.

#### Scenario 1

1. The user enters the own profile page.
2. The user moves into the 'friend' tab.
3. The friend list shows number of common repositories between unfriend button and the friend name like '10 repositories'.
4. If the user clicks the text, a drop list with repositories rolls down.
5. If the user clicks one of the repositories, the user moves into the repository.

#### Scenario 2

1. The user searches the friend's name in the search tab.
2. The user clicks the friend and moves into the profile page.
3. The user can see repository list below the profile page (originally being friend button or notification box exists)
4. If the user clicks one of the repositories, the user moves into the repository.

#### Exceptions
  No common repository exists : shows '0 repository' and empty list and warning message.

#### Acceptance test

- When the user clicks the 'n repositories(n>0)', the repository list is shown, and each repository has to be actually comment among the two users.

### Checking another user's friends <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to check another user's friend list

#### Precondition

- The user has to be signed in.
- Another user has to allow to show the friend list.

#### Scenario

1. The user enters another user's profile page.
2. The user moves into 'friends' tab.
3. Another user's friend list without unfriend button shows up.
4. The user can see how many common repository the friend have.
5. If the user clicks the number of common repository, a drop list with repositories rolls down.
6. If the user clicks one of the repositories and it is not private, the user moves into the repository.

#### Exceptions

- Another user does not allow to show the friend list : shows empty list and warning message.
- The user clicks private repository : an alert shows up and says the repository is private.

#### Acceptance test

### Checking how popular a repository is <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to check how popular a repository is

#### Precondition

- The user has to be signed in.
- The repository allows to see the statistics

#### Scenario

1. The user enters the repository he/she wants by searching or repository tab.
2. The user can see statistics including total number of likes in the repository / total number of comments in the repository / number of forks of the repository on the bottom of the repository main page.

#### Exceptions

The repository does not allow to see the statistics : the statistics part in the page just not appears

#### Acceptance test

 * to be added

### Making a post with the travel route <span style="color:#B000B0">[sprint 4]</span>

#### Actor 

- User who wants to upload/share travel route in the own repository

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters a own repository main page.
2. The user clicks the ‘upload as post’ button placed in the right side of the route.
3. Then the page redirects to post create page with route component.
4. The user can select to post planned route / real travel route / comparing two route in that page.
5. The user can write a text below the route.
6. If the user click create button, then a post containing the travel route is uploaded.
7. If the user click back button, the page redirects to the repository main page.

#### Exceptions

- The route changes while writing the post and then the create button is clicked : alert 'the route has been changed' appears and refresh with newly changed route and original text.

#### Acceptance test

 * to be added

### Seeing a travel route post in the feed <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to see a travel route post in the feed

#### Precondition

- The user doesn't have to be signed in.
- The travel route post is public or opened to friends.

#### Scenario

1. The user enters the feed page and find a travel route post among posts.
2. The user can check how many likes the posts have been gotten below the photos.
3. When click the like button, the user sees an alert which asks for log-in if not logged-in. (If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.) The user leaves like reaction to the post if logged-in.
4. When click the post (route), the user can read all contents and comments.
5. When click the comment add space, the user sees log-in an alert which asks for log-in if not logged-in. (If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.) The user can input comment and add a comment with 'leave a comment' button if logged-in.
6. When click the representative photos of each location in the route, the photo becomes larger, and then if the user clicks the other part, the photo changes back.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Checking my notifications <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to check his/her notifications.

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. There is a notification list below the profile part.
3. If the user click the top of notification list then it pops up bigger in the page and the if the user clicks outside of the notification list, the list changes back.
4. The notification shows likes / comments / friend ask / fork / new posts in the own repository. They are shown as grouped with post / repository if possible.
5. If the user click the notification, the user moves into corresponding appropriate page among post page, repository main page, friends tab.

#### Exceptions

- A notification does not exist anymore when clicked : alert "the notification does not exist anymore" and the page refreshes.

#### Acceptance test

 * to be added

## User Interface Requirements

- [PDF(Individual pages)](https://www.dropbox.com/s/0sd7c1ikz12tjna/ReJourN-desktop.pdf?dl=0)
- Full version with arrows has been attached on the next page.
# Requirements and Specification
**ReJourN - team1**

**Requirements and Specification Document**

**10/15/2021, version 1.0**


## Project Abstract

&nbsp;ReJourN is a **social networking service for travelling, which focuses on storing travel records in a highly customizable and collaborative way**. With ReJourN, users can upload and store their travel photos, comment on them, and categorize them with labels in a way that satisfies users. Also, they can share photos, discussions, and posts with other travel members, with a feature called ‘Repository’. It is also possible to fork travel routes from other repositories and use them as a base reference for planning a new route. Users can plan travel routes before journey, compare the planned route and actual route after journey, and record their route with posts corresponding to each place. Social networking is ReJourN’s another core feature: Users can follow/be followed by other users, and view their repositories and posts. This can give some sort of indirect experience to the viewer, even if they haven’t actually been to that place. They can also discover new posts/users through the ‘Explore’ feature, like any other social networking service. ReJourN focuses on storing travel memories and assets(photos, text, route). Meanwhile, it considers user experience important as well — the main motto of ReJourN is letting users to manage their data in their own way(Categorizing, commenting on photos, setting visibility range, etc.) while keeping the UI simple. --- _218 words_


## Document Revision History

Rev. 1.0 2021-10-15 - initial version


## Customer

&nbsp;ReJourN targets the customers who want to ‘ReJourney’ the shining moments of the journey. To be specific, our main customers will be,

1) Those who are looking for the SNS, specialized for sharing journey.

2) Those who want to plan, discuss, and recall the journey with their travel-mates in a sense of a travel group.

3) Those who are looking for the way to store and cherish the journey throughout their lifetime.


## Competitive Landscape

&nbsp;We investigated an existing travel social networking service ‘Worldee(https://www.worldee.com/)’ and compared it with the service we are planning to implement. Also, we thought about ways to supplement things that Worldee doesn’t cover enough. Our investigation is as follows:

#### Similarities of ‘Worldee’ with ‘ReJourN’

1. We can plan Iteneraries

   In Worldee, we can plan iteneraries, like ReJourN. The most impressive feature of Worldee is that a map shows up when we pick a location, and we can freely add pins to travel routes. However, we have to search for places and handle them in the order of travel route, so it’s inconvenient to change order of the contents, or edit them. In contrast, we pursue convenience and making it possible to see everything ‘at a glance’. So we’re planning to integrate Drag & Drop methods to plan routes.

2. We can view other people’s journeys

   In Worldee, we can see recommended contents in our feeds, such as popular trips, popular travellers, and new trips. Also, we can search with place keywords to find posts. This feature is similar to ReJourN’s ‘Explore’ feature. In addition, Worldee has social features like following/followers like ours. However, while Worldee focuses on the travel place itself, ReJourN considers social, emotional networking more important.

3. We can upload Posts

   In Worldee, a single post consists of ‘Overview’, ‘Itenerary’, and ‘Presentation’. In ‘Overview’, we can add long text, and pick a few(about 5~10) highlight photos to show. ‘Iteneraries’ are added like blog posts, per each travel date. ‘Overview’ is similar to our ‘Post’, but ours is unique in that we can add comments(descriptions) for each photo and we can view them by clicking on the photos, like flipping cards. Moreover, ReJourN’s UI has SNS-ish feelings, and we make sure users to have comfortable experience while viewing stuffs. In contrast, Worldee tends to include lots of information(e.g., long text, lots of photos) in its UI.

#### **Differences of ‘Worldee’ with ‘ReJourN’**

1. Worldee doesn't focus on functioning as SNS

   Worldee contains extremely many functions and the complexity of its website hierarchy is enormous. Therefore, users have to be prepared, and take their time to explore or post something to the site. It is the big obstacle for the users to freely access the website. Considering this fact, Worldee does not focus on functioning as SNS. Instead, it targets the customers who want to manage their travel in a systematic way.

2. Worldee doesn’t provide group repository

   Worldee doesn’t provide group repository, which means that the user can not plan or memorize their trip within a group. People usually go on a trip with their close friends. Using the group repository page of ReJourN, group members can edit their travel route together and make discussions on various topics regarding their journey. Moreover, they can share their posts within a repository and recall their trip together whenever they want.

3. Worldee doesn't provide methods for classify photos

   ReJourN provides several labels for the photos, so that the user can classify the photos by their needs. It boosts the secondary usage of the photos. Users can simply write or edit the comment of each photo any time they want. They can also create the new post in a form(post, diary, v-log, etc) that bestly captures their journey.

&nbsp;To summarize, existing websites that deal with traveling management mainly focuses on the travel site itself and the detailed information about the traveling. ReJourN mainly focuses on, \<SNS specialized for sharing the journey\>, \<emotionally ‘ReJourning’ one’s trip\>, and \<group repository for the group travelers\>. Thoughout our implementation, we will continuously keep these three main concepts and ReJourN will definitely be the most appropriate and touching place for the users to memorize their journey.

## User Stories

### 1. Storage for Travel Record

### Sign up <span style="color:#0080B0">[sprint 2]</span>
#### Actor
- A person who wants to start using the ReJourN service
#### Precondition
- The user should not be in a signed-in state.
#### Scenario
1. The actor enters the login page (`/login`)
2. The actor clicks on the 'Sign up' button on the main page. Then, a pop-up window promprting user info shows up.
3. The actor enters their email address, desired password, username, display name, and bio.
4. The actor clicks the 'Confirm' button. Then the user is alerted 'Welcome to ReJourN', and redirected to the main page. (`/[:user_name]`)
#### Exceptions
- The user tries to sign up with an existing email or username.
    - Alert 'Existing email', or 'Existing username'
#### Acceptance Test
- The user should be able to sign up without any error alert, and be redirected to the main page with 'Welcome to ReJourN!' alert.
### Sign in <span style="color:#0080B0">[sprint 2]</span>
#### Actor
- A person who wants sign in to ReJourN and take advantage of the service 
#### Precondition
- The user should have an available ReJourN account.
- The user should not be in a signed-in state.
#### Scenario
1. The user enters the login page (`/login`)
2. The user enters their email address and password in the fields.
3. The user hits 'Sign in', then the user is redirected to the main page(`/[:user_name]`)
#### Exceptions
- The entered email or password is wrong
    - Alert 'Email or password is wrong.'
#### Acceptance Test
- The user should be able to sign in without any error alert, and be redirected to the main page. In the main page, they should be able to see their profile info on the left sidebar.

### Upload travel photos <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to upload/share their photos to the repo

#### Precondition

- The user has to be signed in.
- The user has to be a member of the repository where they want to upload the photos to.

#### Scenario

1. The user enters the repository they want.
2. The user clicks the ‘Upload’ button placed in the upper-right side of the ‘Photos’ section.
3. File selector window pops up, and the user selects photos from their local storage. (The user can only select image files. *e.g.*, `.jpg`, `.png`, …
4. The uploaded images get added to the photos grid in the ‘Photos’ section.

#### Exceptions

- The image dimension is too big.
  - Automatically resize the image to maximum 960 pixels
- The file size is too big.
  - Limit single uploadable file size to 50MB

#### Acceptance test

 * to be added

### View an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to view a photo existing in a repo

#### Precondition

- The visibility of the repo should be set to ‘public’. If not, the user has to be a member of the repo.

#### Scenario

1. The user browses between existing photos by scrolling up and down in the ‘Photos’ section.
2. The user finds an interesting photo, and clicks on that photo to zoom it up.
3. Then the user enters the focus view — The background goes darker, and the selected photo is zoomed in and placed in the center. The user can view details of the photo at below — comment(description on photo), the uploader of the photo, date taken, date uploaded, place taken

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Edit a comment of an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to take a private note on an existing photo

#### Precondition

- The user has to be a member of the repo which contains the photo they want to comment on.

#### Scenario

1. The user clicks on the photo from the grid on the ‘repository page > Photos’ section, and enters the focus mode.
2. The user clicks on the existing comment in the details field.
3. The comment text changes into an input field. Then the user can edit the content of the comment.
4. The user hits the `Enter` key. Then the input field turns again into a plain text, containing the new version of the comment.

#### Exceptions

- There is no existing comment in the photo.
  - Instead of a comment, show a placeholder text(‘Add a comment…’) and make sure the user can add a comment in the same way via clicking on the placeholder.

#### Acceptance test

 * to be added

### Delete an existing photo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to delete an existing photo in the repo

#### Precondition

- The user has to be a member of the repo which contains the photo they want to delete.

#### Scenario

1. The user clicks on the photo, and enters the focus mode.
2. At the most bottom, there is a button reading ‘Delete.’ The user clicks on this button.
3. An alert — ‘Are you sure to delete this photo? Proceed / Cancel’ — pops up. The user clicks on ‘Proceed’.
4. The photo is deleted. Focus view is closed, and the photo disappears from the grid.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Delete multiple photos from the repo <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to delete multiple photos

#### Precondition

- The user has to be a member of the repo.

#### Scenario

1. The user enters the repo they want.
2. The user right-clicks on one of the photos they want to delete.
3. A context menu appears, and the user selects 'Multiple Select' menu from it.
4. On selecting 'Multiple Select' menu, the user can select as many photos as they want. On clicking each photo, a blue interlace appears around the photo as a sign that it is selected.
5. When finished selecting, the user right-clicks again on one of the photos they've selected.
6. A context menu appears. The user selects 'Delete all' from the menu.
7. The selected photos are deleted, and they disappear from the photos section.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Assign a custom label to existing photos <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- An user who wants to privately categorize the travel photos for their purpose (The actor is trying to assign photos to label ‘A’)

#### Precondition

- The user has to be a member of the repo.
- There has to be an existing label ‘A.’

#### Scenario

1. The user enters the repository page.
2. From the ‘Labels’ section, the user navigates to the label they want to assign to the photos.
3. The user clicks on the `+` button inside the section of the label. Then, selection is activated for the photos in ‘Photos’ section.
4. The user clicks on the photos they want to assign the label. They can toggle selected/unselected state for each photo by clicking on the photo.
5. When finished selecting photos, the user again clicks on the `+` button.
6. The selected photos appear on the photo view section of the label.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Upload a post <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to organize their photos into a post and share their thoughts

#### Precondition

- There should be existing photos in the repo

#### Scenario

##### **Scenario 1**

1. The user clicks on the ‘POSTS’ tab.
2. The user clicks on the `+` button in the posts section. Then the user is redirected to post create page.
3. The user clicks on the `+` button in the ‘Journey’ field. then the user selects a journey(repository) they want to post about, from a dropdown menu. Then, photos in the repository show up in the ‘Photos’ field below.
4. The user inspects the photos and the labels(displayed in the right bottom side of each photo) of them, and decide which photos to include in the post. If the user wants to see the photo bigger: they right-click on the photo, a context menu appears, the user selects 'View image' from the context menu. Then the background goes dark and the image is shown in focus mode(as in viewing photos in the repo page). If the user clicks on the 'X' mark on the upper-right side of the photo, or clicks elsewhere than the photo area, focus mode is closed and the user is back to the post create page.
5. The user clicks on the checkbox placed on the upper right side on each photo. The user does this ‘selecting’ on all photos they want to include in the post.
6. The user types in some text they want to post, in the ‘Text’ input field.
7. The user clicks on the ‘Create’ button on the bottom. Then the user is redirected to the post page they just created.

##### **Scenario 2**

1. The user enters a repo.
2. The user right-clicks on a photo, and a context menu appears. The user selects 'Multiple Select' from the menu.
3. The user clicks on photos they want to select. Then each photo is interlaced with blue to denote that it is selected.
4. The user right-clicks on one of the photos they selected. A context menu appears. The user selects 'Create a post' from the menu.
5. The user is redirected to post create page. In the 'Photos' section, the photos that the user has selected is marked as selected --- The checkbox on these photos are already checked. If they want, they can add more photos via clicking on checkboxes on other photos.
6. Same as 6~7 from Scenario 1.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### View a post <span style="color:#00B000">[sprint 3]</span>

#### Actor

- An user who wants to view an existing post

#### Precondition

- The user should have permission to access the post (the post is public / the post is written by self / the user is a member of the repo the post is contained in)

#### Scenario

##### **Scenario 1 : Access a self-written post from the ‘POSTS’ tab**

1. The user clicks on the ‘POSTS’ tab.
2. The user clicks on the thumbnail photo of the post they want to view. Then the user is redirected to the post view page.

##### **Scenario 2 : Access a post from a repo page**

1. The user enters the repo page.
2. The user clicks on the thumbnail photo of the post, in the ‘Posts’ section. The user is redirected to the post view page.

#### Exceptions

- The user tries to access a post they have no access permission.
  - Show an alert: ‘You have no permission to view this post.’ and redirect to previous page

#### Acceptance test

 * to be added

### Add a label to a repo & set icon of label <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- An user who wants to add a personal label to a repo in order to categorize the photos, and set its icon

#### Precondition

- The user has to be a member of that repo.

#### Scenario

1. The user enters the repo.
2. The user clicks on the '+ New Label' link on the 'Labels' section.
3. A prompt shows up: 'Enter a new label name:', and the user inputs a new label name, and hits `Enter`.
4. The new label name is added beside existing labels at the Labels section. Also, new row for the label appears at the bottom of existing rows for other labels.
5. The user clicks on the label icon, and a file selector window pops up.
6. The user selects an icon image from their local storage, and uploads it.
7. The icon image is set to the image the user has selected.

#### Exceptions

- The icon image dimension is not a square.
  - Prompt the user to select only a square-shaped image.
- The icon image dimension is too big.
  - Limit the icon size to at most 256*256.

#### Acceptance test

 * to be added

### 2. Storage Management with Travel Mates

### Create Repository <span style="color:#0080B0">[sprint 2]</span>

#### Actors

- one member among the same group travelers

#### Precondition

- The member has to be a registered user and logged in

#### Scenario

1) User clicks on the “Fork” button of the post of other person on the post page.
2) User clicks on the “Create” button on the repository list page.
3) Repository create page contains collaborators, repository name, fork, route field.
4) User can search for the collaborators by name when clicking the + button on the ‘Collaborators’ field. When the user checks the user, the user is added to the repository.
5) If the user arrived this page by clicking on the fork button of the post of other person, the route field should be the forked route by default, and the fork field should specify the name of that repository. If the user arrived this page by clicking on the create button on the repositories page, all of the fields should be empty. User can search for the routes by repository name or places when clicking the + button on the ‘Fork’ field. When the user checks the route, the route is displayed on the ‘Route’ field.
6) There is a back create button and a create button. User goes to the repository-group page by clicking the create button. User goes to the previous page that he/she was used to be by clicking the back button.

#### Exceptions

1) The user does not fill in the repository name field.
2) No route is selected.

#### Acceptance Test

- Given the user has filled out all the required fields to create the repository. When the user clicks on the “create” button, the user is successfully redirected to the newly created repository page.

### Attach Place label to the Photo <span style="color:#B000B0">[sprint 4]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

1) User clicks on the + button of one places label.
2) All of the photos have empty circle on the right side. The user can check the photos to add to the corresponding label by clicking on the photos. After user choose all the photos, he/she clicks + button once again, and then the photos are successfully added to the place label.
3) User can register the new place label by clicking on the “new” button on the places field.

#### Exceptions

- The user does not check any photo.

#### Acceptance test

- Given the user has clicked + button after he/she has checked the photos. Then the user should see the newly added photos in the corresponding place label field.

### Invite Additional Group Member <span style="color:#0080B0">[sprint 2]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User clicks on the “invite” button on the Collaborators field on the repository-group page.
- User can search for the collaborators by name when clicking the + button on the ‘Collaborators’ field. When the user checks the user, the user is added to the repository.

#### Exceptions
- Concurrency issues: the other group member has already invited A just at the time when the user was trying to add A

#### Acceptance Test

- The invited user should be added to the repository members right after the “invite” button is clicked.

### See Repository Members Posts <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in.

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User clicks on one of the posts.
- The user is redirected to the post page.

#### Exceptions

 * to be added

#### Acceptance test

- The user should see the post detail page.

### Post Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

1) User clicks on the “Create” button on the discussion field on the repository-group page.
2) Discussion create page contains title, content field.
3) There is a back create button and a create button. User goes to the newly created discussion page by clicking the create button. User is redirected to the group page that he/she was used to be by clicking the back button.

#### Exceptions

- The user does not fill out all the required fields.

#### Acceptance test

- Given the user has filled out all the required fields to post the discussion. When the user clicks on the “create” button, the user is successfully redirected to the newly posted discussion page.

### Edit/Delete Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers. 
- The user is the author of the discussion.

##### Scenario

1) User clicks on the “Edit”/”Delete” button on the specific discussion page.
2) Edit: User sees the title and content field with the initial state of the original discussion. The outlook is just as same as the discussion create page. There is a back edit button and a confirm button. User goes to the edited discussion page by clicking the confirm button. User is redirected to the discussion page that he/she was used to be by clicking the back button.
3) Delete: User sees the alert message, “Are you sure? Your discussion will be deleted”. User goes to the discussion list page by clicking the confirm button.
   Exceptions: Edit - The user does not fill out all the required fields.
   Acceptance test: 
4) Edit: Given the user has filled out all the required fields to edit the discussion. When the user clicks on the “confirm” button, the user is successfully redirected to the edited discussion page. All the comments should remain without any change.
5) Delete: Given the user confirmed the alert message. The user is redirected to the discussion list page. The user should not see the discussion that has just been deleted.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Post Comments to the Discussion <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 

- The member has to be invited to the repository and therefore a member of that group travelers.

#### Scenario

- User fill in the input field of the new comment on the specific discussion page.
- User clicks on the “Post” button after writing some comment.

#### Exceptions

- The user does not fill out the comment input field.

#### Acceptance test

- Given the user has filled out the new comment field to post the comment. When the user clicks on the “Post” button, the user should see the comment added on the comment lists.

### Edit/Delete Comment <span style="color:#00B000">[sprint 3]</span>

#### Actors

- a member in the same group travelers that has been invited to the corresponding repository

#### Precondition

- The member has to be a registered user and logged in. 
- The member has to be invited to the repository and therefore a member of that group travelers. 
- The user is the author of the comment.

#### Scenario

1) User clicks on the “Edit”/”Delete” button of the comment.
2) Edit: User sees the prompt for editing comment, with the initial content of the original comment. User clicks on the confirm button after changing some content and the comment is edited.
3) Delete: User clicks on the “Delete” button and the comment is simply deleted.
   Exceptions: Edit - The user does not fill out the comment input field.
   Acceptance test: 
4) Edit: Given the user has edited the content in prompt. When the user clicks on the “confirm” button, the user sees the discussion page again, with the edited comment.
5) Delete: Given the user clicked on the “Delete” button. The comment is immediatly deleted and the user should not see the comment.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### 3. Visualization and Treating the Travel Route

### Add New Place on Travel Route that Already Visited. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to add already visited places to their travel route.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is the group member of the repository.

#### Scenario

1. User clicks "History" button bottom right to the "Route" text.
2. Tab will changed to 'history tab'.
3. User clicks "Edit" button at the history tab.
4. The page with list of places pops up.
5. User types place's name what he/she wants to add in the search bar at the top.
6. Recommandation based on typed place name will be dropped down from search bar.
7. If user selects one of recommandation, the search bar is populated with the name of the place and drop down list will be rolled up.
8. User clicks "+" button next to search bar. If drop down list hadn't rolled up, drop down list will be rolled up.
9. New place that was in the search bar is added in the list with "time" input field.
10. User can write visited time on the input field if they want.
11. User shuts down the page and travel route will be modified.

#### Exception

- User clicks "+" button with invalid place name.
  - System alert 'Cannot find such place' and search bar cleared.

#### Acceptance test

 * to be added

### Add New Place on Travel Route that Want to Visit. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to add places where they want to visit on their travel route.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is the group member of the repository.

#### Scenario

1. User clicks "Plan" button next to the "History" button.
2. Tab will changed to 'plan tab'.
3. User clicks "Edit" button at the history tab.
4. The page with list of places pops up.
5. User types place's name what he/she wants to add in the search bar at the top.
6. Recommandation based on typed place name will be dropped down from search bar.
7. If user selects one of recommandation, the search bar is populated with the name of the place and drop down list will be rolled up.
8. User clicks "+" button next to search bar. If drop down list hadn't rolled up, drop down list will be rolled up.
9. New place that was in the search bar is added in the list with "time" input field.
10. User can write visited time on the input field if they want.
11. User shuts down the page and travel route will be modified.

#### Exception

- User clicks "+" button with invalid place name.
  - System alert 'Cannot find such place' and search bar cleared.

#### Acceptance test

 * to be added

### Edit New Place on Travel Route on Specific Tab. <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to edit places in their travel route on history tab or plan tab.

#### Precondition

1. User has logged in.
2. User is on the repository page of the travel.
3. User is on the tab what he/she will wants to modify.
4. User is the group member of the repository.

#### Scenario

1. User clicks "Edit" button at the history tab.
2. The page with list of places pops up.
3. User can reorder places in the list with drag-drop.
4. User can delete places in the list by clicking "X" button next to the places.
5. User can modify visited time by writing another text in the time input field.
6. User shut down the page and travel route will be modified.

#### Exception

- Other user already modified path before the user complete modifying path.
  - System alert 'Travel route had been modified. Refresh the page please.' and route not be modified.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Fork Other Repository's Travel Route <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to go to travel by copying travel route from other's repository.

#### Precondition

1. User has logged in.
2. User is on the other's repository page that he/she want to copy.

#### Scenario

1. User clicks "History" or "Plan" tab depending on which path he/she want to copy.
2. User clicks "Fork" button below the "Route" text.
3. System redirects to repository create page.
4. The repository create page indicates at the top which repository's travel route user copied to.

#### Exception

- Owner of the repository delete the repository before clicking fork.
  - System alert 'Repository had been deleted." and redirect user to the user's profile page.
    Owner of the repository modified the travel route before clicking fork.
  - System alert 'Travel route had been modified. Please refresh the page." and doesn't redirect to other page.

#### Acceptance test

 * to be added

### Comparing Planned Travel Route and Real Travel Route <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to compare planned travel route and real travel route.

#### Precondition

1. User has logged in
2. User is at the repository of the travel he/she want.

#### Scenario

1. User clicks "Compare" tab next to the "Plan" button.
2. System indicates both routes from history tab and plan tab.
3. Plan tab's travel route will be indicates with black lines and history tab's travel route will be indicates with thick hazy lines.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Watching Classified Contents with Travel Routes of the Repository <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to looking back travel memories based on travel routes.

#### Precondition

1. User has logged in.
2. User is at the repository of the travel he/she want.

#### Scenario

1. User clicks history tab.
2. User can find travel route and representative photos of travel places float above the places.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Experience the Travel <span style="color:#B000B0">[sprint 4]</span>

#### Actor

- Those who want to recall memories of the journey what he/she went on.
- Those who want to experience someone else's journey.

#### Precondition

1. User has logged in.
2. User is at the repository of the journey he/she want to experience.

#### Scenario

1. User clicks "Journey" button next to the "Route" text.
2. System picks a few random pictures from each place on the travel route and sorts them in chronological order.
3. The page darkens and the first picture appears.
4. User can click on a picture to go to the next picture or click the "x" button in the upper right corner to exit "Journey" immediately.
5. If user clicks on a last picture, "Journey" exit and can see that he/she stays on the page before pressing the "Journey".

#### Exception

- The repository does not have travel route on "History".
  - "Journey" button has been disabled.

- The repository does not contain sufficient photos of each travel place.
  - "Journey" button has been disabled.

#### Acceptance test

 * to be added

### 4. Function as SNS

### Looking around feed while not logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- Not logged-in user who wants to take a look at feed

#### Precondition

- The user is not signed in.
- The user selected to pass the log-in page or enter into feed page directly.

#### Scenario

1. The user scrolls up and down, see the posts one by one.
2. The user can see posts that is public, was uploaded in recent 24 hours and have been gotten the most numerous likes.
3. In each post in the feed, the user can scroll left and right to see all photos with descriptions attached to the post.
4. The user can check how many likes the posts have been gotten below the photos.
5. When click the like button, the user sees an alert which asks for log-in. If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.
6. When click the post (photos or descriptions), the user can read all contents and comments.
7. When click the comment add space, the user sees an alert which asks for log-in. If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.
8. When click the profile photo above the post, the user moves into the profile page of the post uploader.
9. When click the repository name above the post, the user moves into the repository main page.

#### Exceptions

- There's no new posts anymore : user can just see the logo image and a warning message on the feed.

#### Acceptance test

 * to be added

### Looking around feed while logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to take a look at feed

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user scrolls up and down, see the posts one by one.
2. The user can see posts of friend's repositories and the user's repository.
3. If the user scrolls down enough to posts of friend's and the user's are over than The user can see posts that is public, was uploaded in recent 24 hours and have been gotten the most numerous likes.
4. In each post in the feed, the user can scroll left and right to see all photos with descriptions attached to the post.
5. The user can check how many likes the posts have been gotten below the photos.
6. When click the like button, the user leaves a 'like reaction' to the post.
7. When click the post (photos or descriptions), the page redirects to post detail page and the user can read all contents and comments.
8. When click the comment add space, the user can input comment texts.
9. When click + button after inputting comment texts, the comment is uploaded and the page refreshes automatically.
10. The user can also click the like button in the post detail page.
11. When click the profile photo above the post, the user moves into the profile page of the post uploader.
12. When click the repository name above the post, the user moves into the repository main page.

#### Exceptions

- There's no new posts anymore : user can just see the logo image and a warning message on the feed.

#### Acceptance test

 * to be added

### Searching while not logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor

- Not logged-in user who wants to search especial travel place/person/repository

#### Precondition

- The user is not signed in.

- The user selected to pass the log-in page or enter into feed page directly.

#### Scenario

1. The user clicks the 'search' tab and moves into the search page.
2. The user clicks the 'search bar' and a cursor appears in it.
3. While the user types something in the search bar, a drop list appears and show the predicted result divided into three parts: place/person/repository
4. If the user click one of the predicted result, than text in the search bar becomes completed.
5. If the user click the search button then the result shows up. The result lists are divided into three parts place/person/repository. If too many results exist, there is 'show more button'
6. The user can click the top of three parts so that fold the parts and unfold it.
7. The user can move into appropriate profile page or repository main page after clicking person/repository results.
8. If the user clicks place result, the text in the search bar changes into the place name and search tab just shows result of repositories about travels in that place.

- search results are all public contents.

#### Exceptions

There's no appropriate results: the search tab shows just empty each part: place (no results) / person (no results) / repository (no results)

#### Acceptance test

 * to be added

### Searching while logged-in <span style="color:#B07000">[sprint 5]</span>

#### Actor 

- Not logged-in user who wants to search especial travel place/person/repository

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user clicks the 'search' tab and moves into the search page.
2. The user clicks the 'search bar' and a cursor appears in it.
3. While the user types something in the search bar, a drop list appears and show the predicted result diveded into three parts: place/person/repository
4. The user can check one of checkboxs named 'search among friends', 'search among my repositories', 'search among all' next to the search bar. Each of checkboxs mean search range.
5. If the user click one of the predicted result, than text in the search bar becomes completed.
6. If the user click the search button then the result shows up. The result lists are divided into three parts place/person/repository. If too many results exist, there is 'show more button'
7. The user can click the top of three parts so that fold the parts and unfold it.
8. The user can move into appropriate profile page or repository main page after clicking person/repository results.
9. If the user clicks place result, the text in the search bar changes into the place name and search tab just shows result of repositories about travels in that place.

- search results are all public contents.

#### Exceptions

- There's no appropriate results: the search tab shows just empty each part: place (no results) / person (no results) / repository (no results)

#### Acceptance test

 * to be added

### Being friend with another user <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to be friend with another user

#### Precondition

- The user has to be signed in.
- Two users are not already friends.

#### Scenario

1. The user enters another user's profile page with clicking profile image or searching user name.
2. The user can see profiles on the left side of the page.
3. When click the 'add friend' button below the profiles, a notification is sended to that user.
4. If that user allows the message in the notification or friend page, two users become friends.

#### Exceptions

- That user declines the message: a notification lets the user know the friend ask was declined.

#### Acceptance test

- Given the user has clicked the 'add' button, the notification is sent to the friend and is seen at the notification field of the friend's main page.

### Checking my friends <span style="color:#0080B0">[sprint 2]</span>

#### Actor 

- User who wants to check the friends

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. The user clicks the 'friends' tab.
3. Then friends list show up.
4. The user can also search a friend among friends in the friend tab.

#### Exceptions

- No friend exists: list says 'no friend'

#### Acceptance test

 * to be added

### Unfriending <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to unfriend

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. The user clicks the 'friends' tab.
3. Then friends list show up.
4. The user can press 'unfriend' button on the right side of each friend item.
5. The user can also search a friend among friends in the friend tab.
6. Then the user can press 'unfriend' button on the right side of friend item shown up after searching.

#### Exceptions

- The friend is not a friend already: alert 'the friend is already unfriended' and then the page refreshes.

#### Acceptance test

- Given the user pressed 'unfriend' button, when the user clicks the 'friends' tab again, the unfriended friend is not shown in the list.

### Checking common repository with friend <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to check common repositories with a certain friend

#### Precondition

- The user has to be signed in.
- The user has to have a friend.

#### Scenario 1

1. The user enters the own profile page.
2. The user moves into the 'friend' tab.
3. The friend list shows number of common repositories between unfriend button and the friend name like '10 repositories'.
4. If the user clicks the text, a drop list with repositories rolls down.
5. If the user clicks one of the repositories, the user moves into the repository.

#### Scenario 2

1. The user searches the friend's name in the search tab.
2. The user clicks the friend and moves into the profile page.
3. The user can see repository list below the profile page (originally being friend button or notification box exists)
4. If the user clicks one of the repositories, the user moves into the repository.

#### Exceptions
  No common repository exists : shows '0 repository' and empty list and warning message.

#### Acceptance test

- When the user clicks the 'n repositories(n>0)', the repository list is shown, and each repository has to be actually comment among the two users.

### Checking another user's friends <span style="color:#0080B0">[sprint 2]</span>

#### Actor

- User who wants to check another user's friend list

#### Precondition

- The user has to be signed in.
- Another user has to allow to show the friend list.

#### Scenario

1. The user enters another user's profile page.
2. The user moves into 'friends' tab.
3. Another user's friend list without unfriend button shows up.
4. The user can see how many common repository the friend have.
5. If the user clicks the number of common repository, a drop list with repositories rolls down.
6. If the user clicks one of the repositories and it is not private, the user moves into the repository.

#### Exceptions

- Another user does not allow to show the friend list : shows empty list and warning message.
- The user clicks private repository : an alert shows up and says the repository is private.

#### Acceptance test

### Checking how popular a repository is <span style="color:#00B000">[sprint 3]</span>

#### Actor

- User who wants to check how popular a repository is

#### Precondition

- The user has to be signed in.
- The repository allows to see the statistics

#### Scenario

1. The user enters the repository he/she wants by searching or repository tab.
2. The user can see statistics including total number of likes in the repository / total number of comments in the repository / number of forks of the repository on the bottom of the repository main page.

#### Exceptions

The repository does not allow to see the statistics : the statistics part in the page just not appears

#### Acceptance test

 * to be added

### Making a post with the travel route <span style="color:#B000B0">[sprint 4]</span>

#### Actor 

- User who wants to upload/share travel route in the own repository

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters a own repository main page.
2. The user clicks the ‘upload as post’ button placed in the right side of the route.
3. Then the page redirects to post create page with route component.
4. The user can select to post planned route / real travel route / comparing two route in that page.
5. The user can write a text below the route.
6. If the user click create button, then a post containing the travel route is uploaded.
7. If the user click back button, the page redirects to the repository main page.

#### Exceptions

- The route changes while writing the post and then the create button is clicked : alert 'the route has been changed' appears and refresh with newly changed route and original text.

#### Acceptance test

 * to be added

### Seeing a travel route post in the feed <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to see a travel route post in the feed

#### Precondition

- The user doesn't have to be signed in.
- The travel route post is public or opened to friends.

#### Scenario

1. The user enters the feed page and find a travel route post among posts.
2. The user can check how many likes the posts have been gotten below the photos.
3. When click the like button, the user sees an alert which asks for log-in if not logged-in. (If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.) The user leaves like reaction to the post if logged-in.
4. When click the post (route), the user can read all contents and comments.
5. When click the comment add space, the user sees log-in an alert which asks for log-in if not logged-in. (If the user says yes, then the page redirects to log-in page. Else if the user says no or close the alert, the page just remains.) The user can input comment and add a comment with 'leave a comment' button if logged-in.
6. When click the representative photos of each location in the route, the photo becomes larger, and then if the user clicks the other part, the photo changes back.

#### Exceptions

 * to be added

#### Acceptance test

 * to be added

### Checking my notifications <span style="color:#B07000">[sprint 5]</span>

#### Actor

- User who wants to check his/her notifications.

#### Precondition

- The user has to be signed in.

#### Scenario

1. The user enters the own profile page.
2. There is a notification list below the profile part.
3. If the user click the top of notification list then it pops up bigger in the page and the if the user clicks outside of the notification list, the list changes back.
4. The notification shows likes / comments / friend ask / fork / new posts in the own repository. They are shown as grouped with post / repository if possible.
5. If the user click the notification, the user moves into corresponding appropriate page among post page, repository main page, friends tab.

#### Exceptions

- A notification does not exist anymore when clicked : alert "the notification does not exist anymore" and the page refreshes.

#### Acceptance test

 * to be added

## User Interface Requirements

- [PDF(Individual pages)](https://www.dropbox.com/s/0sd7c1ikz12tjna/ReJourN-desktop.pdf?dl=0)
- [Full version with arrows](https://www.dropbox.com/s/5d58xhe2jj27ryg/ReJourN_UserInterface.pdf?dl=0)