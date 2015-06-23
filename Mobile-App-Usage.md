This page will contain notes specific for use by the Let's Do This mobile apps.
- https://github.com/DoSomething/LetsDoThis-Android
- https://github.com/DoSomething/LetsDoThis-iOS

#### Production URLs
Northstar: https://northstar.dosomething.org/v1/

Drupal: https://www.dosomething.org/api/v1/

#### Staging URLs
Northstar: http://northstar-qa.dosomething.org/v1/

Drupal: http://staging.beta.dosomething.org/api/v1/

---

## User

#### Register
https://github.com/DoSomething/northstar/wiki/Spec#registering-a-user
```
POST https://northstar.dosomething.org/v1/users
POST https://api.dosomething.org/v1/users
```

#### Login
https://github.com/DoSomething/northstar/wiki/Spec#logging-in
```
POST https://northstar.dosomething.org/v1/login
POST https://api.dosomething.org/v1/login
```

#### Logout
https://github.com/DoSomething/northstar/wiki/Spec#logging-out
```
POST https://northstar.dosomething.org/v1/logout
POST https://api.dosomething.org/v1/logout
```

#### Get Profile Info
https://github.com/DoSomething/northstar/wiki/Spec#retrieving-a-user
```
GET https://northstar.dosomething.org/v1/users/_id/:_id
GET https://northstar.dosomething.org/v1/users/email/:email
GET https://northstar.dosomething.org/v1/users/mobile/:mobile
GET https://northstar.dosomething.org/v1/users/drupal_id/:drupal_id

GET https://api.dosomething.org/v1/users/_id/:_id
GET https://api.dosomething.org/v1/users/email/:email
GET https://api.dosomething.org/v1/users/mobile/:mobile
GET https://api.dosomething.org/v1/users/drupal_id/:drupal_id
```

#### Update Profile Info
https://github.com/DoSomething/northstar/wiki/Spec#updating-a-user
```
PUT https://northstar.dosomething.org/v1/users/:_id

PUT https://api.dosomething.org/v1/users/:_id
```

#### Add Photo to Profile
https://github.com/DoSomething/northstar/wiki/Spec#creating-a-users-profile-image
```
POST https://northstar.dosomething.org/v1/users/:_id/avatar

POST https://api.dosomething.org/v1/users/:_id/avatar
```

## Campaigns

#### Query for Campaigns

#### Submit Signup Campaigns

#### Submit Reportback Campaigns

#### Get Reportback Photos for a Single Campaign

#### Get Reportback Photos for Multiple Campaigns



## Groups

#### Get Users in My Group

#### Get Reportback Photos for People in My Group


## Kudos

#### Submit a Kudos

#### Remove a Kudos
TBD


## Invites

#### Submit a Campaign Signup with Invite Codes

#### Get My Invite Code to Share