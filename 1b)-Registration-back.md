Create in express.js:

Endpoints for:
* Sign Up
* Refresh tokens (access + refresh)
* Sign In
* Logout
* Editing of profile
* Delete user
* Moderator request
* Accept/deny the request (then I'll make with messages)
* Subscribe/unsubscribe 
   * Every subscription is a session in DB with a 5-minute interval between different sessions of subscribes from user1 to user2
   * ID of transaction - follower - goal - start date - end date (if "start date" == "end date" - follower still follows)
* Show list of subscribers
* Show list of subscriptions
* Show statistics of 1 subscriber (with his subscription)
* Show statistics of number of followers