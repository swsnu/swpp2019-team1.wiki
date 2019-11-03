# Matchmaker Requirements and Specification Document

## Document Revision History
_Rev. 1.0 2019-10-05 - initial version_sprint1  <br>
_Rev. 1.1 2019-10-19 - Frontend UI changed_sprint2

## Project Abstract
 &nbsp; Grouping service for random people to gather together. People can meet others using this service and do activities together. Sometimes, we have to find random people. This can happen voluntarily for some people and in some cases, we have to meet random people for different reasons such as a lack of available people. This service fits well for those users. Users can create a “Match” so that they can find people to do activities together and also users can participate in some Matches which are already made. This service also recommends some activities that would match well with the users using preset and ML-based recommendations.  
 &nbsp; After the Match is made, they can talk to each other in chat rooms. Hosts can send notices for the participants or edit their dates or places. Participants get this information through notifications. When some look odd, participants can report them and moderators including the hosts can kick and block them out. Also, after the users meet, they evaluate each other or also report some odd users. Since this is about people, this can potentially have commercial possibilities when this service becomes finally released in the world.

***

## Customer
 &nbsp; Normal people who are not usually busy, would need some people to spend time with but give up because it’s time-consuming and needs extra effort to become close to each other. Also, common thoughts would define these kinds of gatherings as insincere things to do. However, sometimes, we have this desire to meet random people or at least, when you need anyone to do the activity together but don’t have available people, sometimes this is quite needed. Traditional ways of getting people are not intuitive, and sometimes requires much more time. This service would be the solution and eventually become everyone’s life.  
 &nbsp; So generally, all the people, though this service might focus on young people who are actively participating in new activities, are our general customers except those who are not familiar with internet services. They can find someone at least once in a lifetime, a person to do something together. Elderly people can also find someone to play traditional games together. However, our general customers are some young people who are passionate about trying new activities with new people. They would be willing to make a new Match and participate in the new Match.

***

## Competitive Landscape
![Meetup logo](https://www.meetup.com/mu_static/ko-KR/logo--script.004ada05.svg)  
 &nbsp; Launched 17 years ago, Meetup has more than 35 million people using this service and 225000 groups in about 200 different countries.  
 &nbsp; However, since this service is not operated by a Korean company, activities are not adjusted to Korean users but focused on language exchange. This is quite natural considering that this is a long-run well-known service so many foreigners are using it.  
 &nbsp; We sometimes want to meet people with different motivations, plan on different activities, and Koreans tend to get attracted to specific topics.  
 &nbsp; Considering Netflix, though it’s not quite related to our service, which provides interesting additional VODs with Korean actors and actresses, there should be some efforts to dive deeply into the Koreans’ lives. So we would recommend some activities for people who are going to create new activities considering what is going on in Korea or what is popular among Koreans. Also, we would focus on users in their 20’s to make this service seem special and precious for the users. We would add features like chatting and rating people, etc, so that this service should focus on what it should do.  

***

## User Stories
Features for the first iteration(Sprint 2).

### Sign up
* Scenario: A user wants to create a Matchmaker account
* Acceptance Test:
  1. Given the user is on the sign-up page
  2. When the user fills out all required fields
  3. And the user clicks the 'Sign Up' button
  4. Then the user's account is created
  5. And the user is redirected to the main page
* Exceptions:
  * When the user doesn't fill out all required fields, or he fills out some fields with invalid inputs.
  * Then the user sees invalid input boxes highlighted with a red border and the message that says the input values are wrong and need to be fixed accordingly.

### Login
* Scenario: A user wants to log in to get access to services for registered users
* Acceptance Test:
  1. Given the user is not logged in
  2. When the user clicks the ‘Login’ button in the page header, or he tries to access a page for registered users only
  3. Then the user is redirected to the login page
  4. When the user fills in the email address and password
  5. And the user clicks the 'Login' button
  6. Then the user is logged in
  7. And the user is redirected to the main page
* Exceptions:
  * When the user inputs wrong email and password
  * Then the user sees the ‘Wrong email or password’ message

### Logout
* Scenario: A user wants to logout
* Acceptance Test:
  1. Given the user is logged in
  2. When the user clicks the ‘Logout’ button
  3. Then the user is logged out
  4. And the user is redirected to the main page

### Expire login session
* Scenario: A user does nothing for 24 hours
* Acceptance Test:
  1. Given the user is logged in
  2. When the user does nothing for 24 hours
  3. Then the user is logged out
  4. And the user is redirected to the main page

### Create a Match
* Scenario: A user wants to host a Match
* Acceptance Test:
  1. Given the user is logged in
  2. When the user clicks 'Create New' button on the home page or search page
  3. Then the user is redirected to 'Create Matching' page
  4. When the user fills out the form
  5. And the user clicks 'Create' button
  6. Then the user sees the 'Created' message as pop up
  7. And the matching is created
  8. And the user is redirected to the Matching Detail page
*  Exceptions:
  * When the user doesn't fill out all required fields
  * Then the 'Create' button is disabled

### Join a match
* Scenario: A user wants to join a match
* Acceptance Test:
  1. Given the user is on the Match detail page.
  2. And the user is not a member of the Match
  3. When the user clicks the “Join” button.
  4. Then the user becomes a member of the Match.
  5. And the user sees ‘Enter Chatroom’ and ‘Quit’ button instead of ‘Join’

### List all ‘joinable’ open Matches
* Scenario: A user wants to see all the Matches that he can join.
* Acceptance test:
  1. Given the user is on the Match list page
  2. When the user selects a category, location, or time.
  3. Then the user is redirected to the Match list page
  4. And the user can see the Matches that satisfy the user’s option

### Search for a Match
* Scenario: A user wants to search for matches with a keyword
* Acceptance Test:
  1. Given the user is on the Match list page
  2. When the user fills out the search form
  3. And the user clicks the “Search” button
  4. Then the user gets the result
* Exceptions:
  * When the user input nothing
  * Then the user sees all matches.

## Features for future iterations

### Chat
* Scenario: A user wants to chat with other attendees of the Match.
* Acceptance Test: 
  1. Given the user is an attendee of the Match
  2. And the user is on the Match detail page
  3. When the user clicks the “Enter Chatroom” button
  4. Then the user is redirected to the chat room page.
  5. And the user can chat with other attendees of the Match.
* Exceptions: 
  * When the match is finished
  * Then the user sees ‘Rate Matching’ button instead of ‘Enter Chatroom’

### Rate
* Scenario: A user wants to rate the Match.
* Acceptance Test:
  1. Given the user is on the Match detail page
  2. And the user is an attendee of the Match
  3. When the user clicks the “Rate” button(1-5 stars) 
  4. Then the match is rated

### Report a user
* Scenario: A user wants to report another user who acted inappropriately or maliciously.
* Acceptance Test:
  1. Given the user is on the Chatroom page
  2. When the user clicks malicious user
  3. Then the action list will pop up.
  4. When the user clicks the ‘Report’ button
  5. Then the ‘Report User’ window will pop up.
  6. When the user fills report detail for the reason in the input box
  7. And the user clicks the ‘Report’ button
  8. Then the malicious user is reported.
* Exceptions: 
  * When the user does not fill in the report detail
  * Then the ‘Report’ button will be disabled

### Calendar
* Scenario: A user wants to see his/her Matches in a calendar
* Acceptance Test:
  1. Given the user is an attendee of some Matches
  2. When the user clicks “My page” button
  3. Then the user is redirected to “Profile” page
  4. And the user can see his Matches in a calendar UI

### Interest-based recommendation
* Scenario: A user wants to get recommendations of Matches he may be interested in
* Acceptance Test:
  1. Given the user is on the “Profile” page
  2.   When the user clicks “Edit Interests” button
  3. And the user selects interests
  4. Then the user can get recommendations based on his interests in the home page

### ML-based auto-classification
* Scenario: A user wants an auto-classification when he creates a Match
* Acceptance Test:
  1. Given the user is on the “Create a Match” page
  2. When the user fills out the title form
  3. Then the natural language processing system classifies category, set location and time automatically.

### New attendee notification
* Scenario: A user gets notification of new attendee on a Match that he hosts
* Acceptance Test:
  1. Given the user is a host of the Match
  2. When a new attendee joined the Match
  3. Then the host user gets a notification

### Notice by host
* Scenario: Host posts new notice about his/her matching
* Acceptance Test:
  1. Given the user is host of one matching
  2. And the user is on the detail page of the matching.
  3. When the user clicks the ‘Notice’ button
  4. Then ‘Add Notice’ window will pop up
  5. When the user fills new notification in the input box
  6. And the user clicks ‘Notice’ button
  7. Then new notification is added to matching detail page
  8. And all attendees of this matching get a notification of it.

### Send a direct message
* Scenario: A user wants to send a message to another user 
* Acceptance Test:
  1. Given the user is logged in
  2. And the user is in the “Profile” page of another user
  3. When the user clicks “Send a message” button
  4. And the user fills out the form
  5. Then the message is sent 
* Exceptions: 
  * When the user is not logged in
  * Then the user cannot see “Send a message” button
  * When the user does not fill in the blank
  * Then the “Confirm” button will be disabled


***

## User Interface Requirements
![UI1](https://user-images.githubusercontent.com/15064156/68087620-080d8300-fe9b-11e9-952b-44a2585ebf89.png)
![UI2](https://user-images.githubusercontent.com/15064156/67136309-8a713280-f25f-11e9-9ea9-b7bebee3bc7e.png)