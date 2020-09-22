Welcome to the TL-backend wiki!

---
# Master table of contents
## Auth Controller
- [Sign in](AuthController#sign-in)
    - [Login Request](AuthController#login-request)
- [Refresh token](AuthController#refresh-token)
- [Sign up](AuthController#sign-up)
    - [Signup Request](AuthController#signup-request)
    - [Message Response](AuthController#message-response)
- [Logout](AuthController#logout)
- [Reset password](AuthController#reset-password)
- [Reset Password Change](AuthController#reset-password-change)
    - [Password Reset Request](AuthController#password-reset-request)




---
## Event Controller
- [Create event](EventController#create-event)
    - [Event](EventController#event)
- [Create events](EventController#create-events)
- [Add pictures](EventController#add-pictures)
- [Add pictures URL](EventController#add-pictures-URL)
- [Delete event](EventController#delete-event)
- [Get events by timeline id](EventController#get-events-by-timeline-id)
    - [Event Response](EventController#event-response)
- [Get all subEvents by main timelineId](EventController#get-all-subevents-by-main-timelineid)






---
## File Controller
- [Delete resources](FileController#delete-resources)






---
## Statistics Controller
- [Homepage view](StatisticsController#homepage-view)
- [Get all statistics](StatisticsController#get-all-statistics)
    - [Statistics](StatisticsController#statistics)
- [Get all devices](StatisticsController#get-all-devices)
- [Create review](StatisticsController#create-review)
    - [Review](StatisticsController#review)
- [Get locations](StatisticsController#get-locations)
    - [Stat response](StatisticsController#stat-response)
- [Get views](StatisticsController#get-views)
- [Get profile locations](StatisticsController#get-profile-locations)
- [Get profile views](StatisticsController#get-profile-views)
- [Create backup](StatisticsController#create-backup)
- [Restore backup](StatisticsController#restore-backup)
- [Update geolocation](StatisticsController#update-geolocation)





---
## Timeline Controller
- [Create timeline](TimelineController#create-timeline)
    - [Timeline](TimelineController#timeline)
- [Create timelines](TimelineController#create-timelines)
- [Add pictures](TimelineController#add-pictures)
- [Add pictures url](TimelineController#add-pictures-url)
- [Like timeline](TimelineController#like-timeline)
- [Make active](TimelineController#make-active)
- [Dislike timeline](TimelineController#dislike-timeline)
- [Delete main timeline](TimelineController#delete-main-timeline)
- [Delete user timelines](TimelineController#delete-user-timelines)
- [Get reported](TimelineController#get-reported)
- [Get user timelines](TimelineController#get-user-timelines)
- [Get homepage special](TimelineController#get-homepage-special)
- [Homepage timelines](TimelineController#homepage-timelines)
    - [Homepage request](TimelineController#homepage-request)
- [Get timeline by id](TimelineController#get-timeline-by-id)
- [Get timeline by id editor](TimelineController#get-timeline-by-id-editor)
- [Report timeline](TimelineController#report-timeline)
- [Unreport timeline](TimelineController#unreport-timeline)
- [Premium view](TimelineController#premium-view)
- [Get timeline by event id](TimelineController#get-timeline-by-event-id)
- [Search timelines](TimelineController#search-timelines)
- [Get all timelines](TimelineController#get-all-timelines)





---
## User Controller
- [Delete user](UserController#delete-user)
- [Get all users](UserController#get-all-users)
- [Change email](UserController#change-email)
- [Create subscription](UserController#create-subscription)
    - [Subscription request](UserController#subscription-request)
- [Cancel subscription](UserController#cancel-subscription)
- [Change name](UserController#change-name)
- [Change password](UserController#change-password)
    - [Password reset request](UserController#password-reset-request)
- [Check subscription](UserController#check-subscription)
- [Get notifications](UserController#get-notifications)
- [Block user](UserController#block-user)
- [Unblock user](UserController#unblock-user)
- [Check user](UserController#check-user)
- [Follow user](UserController#follow-user)




---
## ResponsesModels
- [Jwt Response](ResponsesModels#jwt-response)
- [User Response](ResponsesModels#user-response)
- [Timeline response](ResponsesModels#timeline-response)
- [Full timeline response](ResponsesModels#full-timeline-response)
- [Interaction Event](ResponsesModels#interaction-event)
- [File resource](ResponsesModels#file-resource)
- [Device Info](ResponsesModels#device-info)
- [User](ResponsesModels#user)
- [Notification](ResponsesModels#notification)
- [Notification message](ResponsesModels#notification-message)
- [Password reset token](ResponsesModels#password-reset-token)




---
## Additional info
<code>auth</code> and <code>public</code> path does not require jwt token.


## Notes
**[MessageResponse](AuthController#message-response) should be implemented to all endpoints.**