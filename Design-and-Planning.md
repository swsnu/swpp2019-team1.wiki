# Matchmaker Design and Planning Document

## Document Revision History
_Rev. 1.0 2019-10-19 - initial version_sprint2

## System Architecture
Image Here

### Model - Django
This is django model diagram. Following diagram was drawn using the **MySQL Workbench** Program.
![DB](https://user-images.githubusercontent.com/15064156/67115635-a8b43f80-f219-11e9-870c-3b249aa07908.png)


### View - React
Brief view relationship is as following
![Picture1](https://user-images.githubusercontent.com/15064156/67136307-89400580-f25f-11e9-8237-ef33aca581ce.png)
![Picture2](https://user-images.githubusercontent.com/15064156/67136309-8a713280-f25f-11e9-9ea9-b7bebee3bc7e.png)


### Controller - Redux
### Deployment


***

## Design Details
### Frontend Design

### Frontend Components

#### Containers
1. Home

   - componentDidMount()
     - calls getNewMatches(),  getHotMatches(), getRecommendedMatches().
     - updates state of store by dispatching actions.

   - onClickCreate()
     - redirects to ''/match/create".
   - onClickMatch(number)
     - redirects to "/match/:id" .

2. Header

   - onClickSignOut()
     - dispatches SIGN_OUT action to UserReducer by calling signOut().
   - onClickSignIn()
     - redirects to "/login".
   - onClickMyPage()
     - redirects to "/profile/:id".
   - onClickMatchMaker()
     - redirects to "/home".

3. SignIn

   - onClickSignIn()
     - dispatches SIGN_IN action to UserReducer by calling signIn().
     - redirects to "/home" with successful dispatching.
   - onClickSignUp()
     - redirects to "/register"
   - validateForm()
     - validates email and password in state.
     - returns true if values of state is valid. else, returns false.
   - handleInputXXXChange()
     - XXX is mapped with state. (email and password)
     - updates state when called by components which are passed this method to, as prop.

4. SignUp

   - onClickSignUp()
     - dispatches SIGN_UP action to UserReducer by calling signUp().
     - redirects to "/home" with successful dispatching.
   - validateForm()
     - validates state.
     - returns true if values of state are valid. else, returns false.
   - handleInputXXXChange()
     - XXX is mapped with state. (email, password, ...)
     - updates state when called by components which are passed this method to, as prop.

5. MathchDetail

   - onClickEdit()
     - redirects to "/match/:id/edit".
   - onClickCancel()
     - redirects to previous page.
   - onClickJoin()
     - dispatches JOIN_MATCH action to MatchReducer by calling joinMatch().
     - redirects to "/match/:id/chat" with successful dispatching.
   - onClickQuit()
     - dispatches QUIT_MATCH action to MatchReducer by calling quitMatch().
   - onClickUser()
     - redirects to "/profile/:id".

6. MatchCreate

   - componentDidMount()
     - dispatches GET_CURRENT_USER action to UserReducy by calling getCurrentUser().
     - updates state of store by dispatching actions.

   - onClickCreate()
     - dispatches CREATE_MATCH action to MatchReducer by calling CreateMatch().
     - redirects to "/match/:id" with successful dispatching.
   - validateForm()
     - validates state.
     - returns true if values of state are valid. else, returns false.
   - handleLocationSearch()
     - updates state when called by LocationPopUp which are passed this method to, as prop.
   - handleInputXXXChange()
     - XXX is mapped with state. (matchName, matchThumbnail, ...)
     - updates state when called by components which are passed this method to, as prop.

7. MatchEdit

   - methods with duplicated name with MatchCreate have same functionality if not mentioned.
   - componentDidMount()
     - dispatches GET_CURRENT_USER action to UserReducy by calling getCurrentUser().
     - updates state of store by dispatching actions.
     - redirects to previous page user is not host of match.
   - onClickConfirm()
     - dispatches CHANGE_MATCH_INFO action to MatchReducer by calling changeMatchInfo().
     - redirects to "/match/:id" with successful dispatching.
   - isHost()
     - return true if currentUser.idUser == matchInfo.hostUserId.


### Frontend Relations
### Backend Design
Below are API endpoints for our application:

|API|GET|POST|PUT|DELETE|PATCH|
|:-----|:-----:|:-----:|:-----:|:-----:|:-----:|
|api/signin|X|Provide an access key|X|X|X|
|api/signout|X|Discard an access key|X|X|X|
|api/signup|X|Add a new user|X|X|X|
|api/user|Simple info & notifications|X|X|X|X|
|api/user/:id|User profile in detail|Edit profile|X|X|X|
|api/user/:id/report|X|Report user|X|X|X|
|api/match|X|Create new match|X|X|X|
|api/match/:id|Match detail|X|Edit match|Delete match|Match rating|
|api/match/:id/join|X|Join match|X|Quit match|X|
|api/match/new|New matches|X|X|X|X|
|api/match/hot|Hot matches|X|X|X|X|
|api/match/recommend/:id|Recommended matches|X|X|X|X|
|api/search|Search Result|X|X|X|X|
|api/notification|X|Create new notification|X|X|X|
|api/notification/:id|X|X|X|Delete notification|Read check|
|api/chat/:id|External Chatting API|||||
|api/map|Google Map API|||||

***

## Implementation Plan
// TODO Implementation Plan Here

***

## Testing Plan
### Unit Testing
### Functional Testing
### Acceptance & Integration Testing