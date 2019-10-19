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