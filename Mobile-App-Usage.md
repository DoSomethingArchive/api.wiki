This page will contain notes specific for use by the Let's Do This mobile apps.
- https://github.com/DoSomething/LetsDoThis-Android
- https://github.com/DoSomething/LetsDoThis-iOS

#### Production URLs
- Northstar: https://northstar.dosomething.org/v1/
- Drupal: https://www.dosomething.org/api/v1/

#### Staging URLs
- Northstar: http://northstar-qa.dosomething.org/v1/
- Drupal: http://staging.beta.dosomething.org/api/v1/

---

## User

#### Register
https://github.com/DoSomething/northstar/wiki/Spec#registering-a-user
```
POST https://northstar.dosomething.org/v1/users
or POST https://api.dosomething.org/v1/users
```

#### Login
https://github.com/DoSomething/northstar/wiki/Spec#logging-in
```
POST https://northstar.dosomething.org/v1/login
or POST https://api.dosomething.org/v1/login
```

#### Logout
https://github.com/DoSomething/northstar/wiki/Spec#logging-out
```
POST https://northstar.dosomething.org/v1/logout
or POST https://api.dosomething.org/v1/logout
```

#### Get Profile Info
This will include both identifying user information (like name, email, profile photo, etc) and the user's campaign activity (signups and reportbacks).

https://github.com/DoSomething/northstar/wiki/Spec#retrieving-a-user
```
GET https://northstar.dosomething.org/v1/users/_id/:_id
GET https://northstar.dosomething.org/v1/users/email/:email
GET https://northstar.dosomething.org/v1/users/mobile/:mobile
GET https://northstar.dosomething.org/v1/users/drupal_id/:drupal_id

or

GET https://api.dosomething.org/v1/users/_id/:_id
GET https://api.dosomething.org/v1/users/email/:email
GET https://api.dosomething.org/v1/users/mobile/:mobile
GET https://api.dosomething.org/v1/users/drupal_id/:drupal_id
```

#### Update Profile Info
https://github.com/DoSomething/northstar/wiki/Spec#updating-a-user
```
PUT https://northstar.dosomething.org/v1/users/:_id
or PUT https://api.dosomething.org/v1/users/:_id
```

#### Add Photo to Profile
https://github.com/DoSomething/northstar/wiki/Spec#creating-a-users-profile-image
```
POST https://northstar.dosomething.org/v1/users/:_id/avatar
or POST https://api.dosomething.org/v1/users/:_id/avatar
```

## Campaigns

#### Query for Campaigns
https://github.com/DoSomething/dosomething/wiki/API#retrieve-all-active-campaigns
```
GET https://www.dosomething.org/api/v1/campaigns.json?mobile_app=1&term_ids=1300,1301,1302,1303
```

**Additional Notes:**
- `mobile_app`: indicates that it should return campaigns that are marked to be available for the mobile app
- `term_ids`: The ids `1300`, `1301`, `1302` and `1303` map to the groups bro, fem, artsy and social (not final copy). These groups will remain the same from month to month. The responsibility is on the content-side to update the campaigns each month.

**Production IDs:**

name | id
-----|---
bro    | 1300
fem    | 1301
artsy  | 1302
social | 1303

**Staging IDs:**

name | id
-----|---
bro    | 667
fem    | 668
artsy  | 669
social | 670

#### What Does the Campaign Response Map to in the App?
_Coming soon_

#### Submit Signup Campaigns
https://github.com/DoSomething/northstar/wiki/Spec#submitting-a-campaign-sign-up
```
POST https://northstar.dosomething.org/v1/user/campaigns/:campaign_id/signup
or POST https://api.dosomething.org/v1/user/campaigns/:campaign_id/signup
```

#### Submit Reportback Campaigns
https://github.com/DoSomething/northstar/wiki/Spec#submitting-a-campaign-report-back
```
POST https://northstar.dosomething.org/v1/user/campaigns/:campaign_id/reportback
or POST https://api.dosomething.org/v1/user/campaigns/:campaign_id/reportback
```

#### Get Reportback Photos for a Single Campaign
https://github.com/DoSomething/dosomething/wiki/API#retrieve-a-collection-of-reportback-items
```
GET https://www.dosomething.org/api/v1/reportback-items.json?campaigns=:campaign_id
```

#### Get Reportback Photos for Multiple Campaigns
https://github.com/DoSomething/dosomething/wiki/API#retrieve-a-collection-of-reportback-items
```
GET https://www.dosomething.org/api/v1/reportback-items.json?campaigns=:campaign_id_0,:campaign_id_1,:campaign_id_N
```


## Groups

#### Get Users in My Group
https://github.com/DoSomething/northstar/wiki/Spec#get-signup-group
```
GET https://northstar.dosomething.org/v1/signup-group/:group_id
or GET https://api.dosomething.org/v1/signup-group/:group_id
```

**How do I know my group id?**
- Query your user profile for the campaign you have signed up for
- For that campaign, if you have a `signup_source`, that's your group id. If not, then you use your `signup_id`

#### Get Reportback Photos for People in My Group

1) Get the user campaign info to find the user's group id. There's a couple endpoints you can hit to retrieve this:

- `GET api.dosomething.org/v1/users/:term/:identifier` - it'll give all user information
- `GET api.dosomething.org/v1/users/:term/:identifier/campaigns` - just returns the user's campaign info from their profile
- `GET api.dosomething.org/v1/users/campaigns/:campaign_id` - if you know the specific campaign you need to work with, here's another way of getting it

  Each returned campaign object will come with a signup_id and possibly a signup_source. If the signup_source is non-null and is a number, then that's the group id. Otherwise, the signup_id is the group id.

2) With the group id retrieved from the previous step, find out who else is in the group.

- `GET api.dosomething.org/v1/signup-group/:group_id` - This returns an object containing an array of users. Each user will have campaigns info. From this you can find the relevant campaign and the reportback_id, if any.

3) For each reportback_id, get the reportback info.

- `GET www.dosomething.org/api/v1/reportbacks/:reportback_id.json`

## Kudos

#### Submit a Kudos
https://github.com/DoSomething/northstar/wiki/Spec#submit-kudos
```
POST https://northstar.dosomething.org/v1/kudos
or POST https://api.dosomething.org/v1/kudos
```

**Kudos mappings (Production):**

name | term id | asset
-----|---------|------
crown   | 1271 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Crown.png
diamond | 1272 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Diamond.png
fire    | 1273 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Fire.png
heart   | 1274 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Heart.png
kudos   | 1275 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Kudos.png
lightbulb | 1276 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Lightbulb.png
pizza   | 1277 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Pizza.png
planet  | 1278 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Planet.png
poo     | 1279 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Poo.png
skull   | 1280 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Skull.png
trophy  | 1281 | https://github.com/DoSomething/product/blob/master/LetsDoThis/Assets/Kudos/Trophy.png

**Kudos mappings (Staging):**

name | term id
-----|--------
crown   | 638
diamond | 639
fire    | 640
heart   | 641
kudos   | 642
lightbulb | 643
pizza   | 644
planet  | 645
poo     | 646
skull   | 647
trophy  | 648

#### Remove a Kudos
TBD


## Invites

#### Submit a Campaign Signup with Invite Codes
_Coming soon_

#### Get My Invite Code to Share
_Coming soon_