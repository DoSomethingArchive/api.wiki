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
_Coming soon_

#### Get Reportback Photos for Multiple Campaigns
_Coming soon_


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