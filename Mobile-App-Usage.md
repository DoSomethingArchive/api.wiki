This page will contain notes specific for use by the Let's Do This mobile apps.
- https://github.com/DoSomething/LetsDoThis-Android
- https://github.com/DoSomething/LetsDoThis-iOS

#### Production URLs
- Northstar: https://northstar.dosomething.org/v1/
- Drupal: https://www.dosomething.org/api/v1/

#### Staging URLs
- Northstar: http://northstar-qa.dosomething.org/v1/
- Drupal: http://staging.beta.dosomething.org/api/v1/

#### Thor URLs
- Northstar: https://api-thor.dosomething.org/v1
- Drupal: https://thor.dosomething.org/api/v1

---

## User

#### Register
https://github.com/DoSomething/northstar/wiki/Spec#registering-a-user
```
POST https://northstar.dosomething.org/v1/users
or POST https://api.dosomething.org/v1/users
```

For the `source` parameter, on iOS use `letsdothis_ios` and on Android use `letsdothis_android`.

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

#### Get User Report Back Info
1) Retrieve user information from Northstar. The response object will provide a `reportback_id` that references the user's report back content for a given campaign.

- https://github.com/DoSomething/northstar/wiki/Spec#retrieving-a-users-campaigns
- See [Get Profile Info](#get-profile-info) above for more options
```
GET https://northstar.dosomething.org/v1/users/_id/:_id
```

2) Retrieve reportback from the dosomething/Drupal API.

- https://github.com/DoSomething/dosomething/wiki/API#retrieve-a-specific-reportback
```
GET https://www.dosomething.org/api/v1/reportbacks/:reportback_id.json
```

## Campaigns

#### Query for a Single Campaign
https://github.com/DoSomething/dosomething/wiki/API#retrieve-all-active-campaigns
```
GET https://www.dosomething.org/api/v1/campaigns.json?mobile_app=1&ids=:campaign_id
```

#### Query for Campaigns by Taxonomy Term
https://github.com/DoSomething/dosomething/wiki/API#retrieve-all-active-campaigns
```
GET https://www.dosomething.org/api/v1/campaigns.json?term_ids=1300
```

##### Getting Taxonomy Term Display Names

https://github.com/DoSomething/phoenix/wiki/API#retrieve-individual-term

Display names for taxonomy terms can be retrieved from Phoenix. The `name` property in the response is what you'll display as the term's title.

```
GET https://www.dosomething.org/api/v1/taxonomy_term/:term_id.json
```

**Example:**
```
GET https://www.dosomething.org/api/v1/taxonomy_term/1300.json
```
#### What Does the Campaign Response Map to in the App?

- `data[:index].cover_image.default.sizes.landscape.uri`: Campaign image
- `data[:index].title`: Main title for campaign _(ex: Music March Out)_
- `data[:index].tagline`: Call to action tagline _(ex: Run a musical walk out...)_
- `data[:index].solutions.copy.raw`: Solution statement 1 _(ex: Showing your school board that...)_
- `data[:index].solutions.support_copy.raw`: Solution statement 2 _(ex: Fight for music by taking up...)_
- "When you're done, submit your photo...": This copy is static and used for every campaign. Not taken from web anywhere.

###### [Upload Reportback](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Reportback/Upload%20Reportback*.png)
- `data[:index].reportback_info.noun`: reportback noun
- `data[:index].reportback_info.verb`: reportback verb
- The two above combine to describe what action the user has taken. "Number of :noun :verb" _(ex: Number of protesters attended.)_

#### Submit Signup Campaigns
https://github.com/DoSomething/northstar/wiki/Spec#submitting-a-campaign-sign-up
```
POST https://northstar.dosomething.org/v1/signups
```

For the `source` parameter, on iOS use `letsdothis_ios` and on Android use `letsdothis_android`.

#### Submit Reportback Campaigns
https://github.com/DoSomething/northstar/wiki/Spec#submitting-a-campaign-report-back
```
POST https://northstar.dosomething.org/v1/reportbacks
```

For the `source` parameter, on iOS use `letsdothis_ios` and on Android use `letsdothis_android`.

#### Get Reportback Photos for a Single Campaign
Use this to get photos to display in the Campaign Detail
https://github.com/DoSomething/dosomething/wiki/API#retrieve-a-collection-of-reportback-items
```
GET https://www.dosomething.org/api/v1/reportback-items.json?campaigns=:campaign_id
```

##### 3.0.1

Photos should display in order from promoted then to approved

1. Get photos that are promoted - `/reportback-items.json?campaigns=:campaign_id&status=promoted&count=20`
2. You'll know promoted photos are done when the response returns an error object
3. Get photos that are approved - `/reportback-items.json?campaigns=:campaign_id&status=approved&count=20`

##### 3.0.6

Photos should infinite scroll. Android accomplishes this by querying for photos 20 at a time and when the scroll nears the end of the list of photos, it'll query for 20 more.

#### Get Reportback Photos for Multiple Campaigns
Use this to get photos to display in the Main Feed.

https://github.com/DoSomething/dosomething/wiki/API#retrieve-a-collection-of-reportback-items
```
GET https://www.dosomething.org/api/v1/reportback-items.json?campaigns=:campaign_id_0,:campaign_id_1,:campaign_id_N
```

*2.0.8* and *2.0.9* cover the promoted-to-approved order and the infinite scroll requirements for this screen. Use a similar strategy as the above *Getting Reportback Photos for a Single Campaign* section.

## Push Notifications

For push notifications, we'll be using [Parse](https://parse.com/).

#### Register for Push Notifications

1. Initialize Parse on the app
2. Get the Parse installation ID
3. Submit the Parse installation ID to the [PUT /users/:user_id](https://github.com/DoSomething/northstar/wiki/Spec#updating-a-user) endpoint, including the installation ID in the request body under `parse_installation_ids`.

#### Receiving Push Notifications

_One moment please..._

## Google Analytics

#### Tracking ID

See [here](https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This#google-analytics).

#### Screen Names

For tracking screen views, use the names below.

##### Main Feed - by Interest Group

- `taxonomy-term/:id` [\[ref\]](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Main%20Feed.png)

##### Campaign detail - by different states

- `campaign/:id/completed` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Campaign%20Post-Reportback.png)]: View for a campaign the user has already submitted a reportback for
- `campaign/:id/proveit` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Campaign%20Detail.png)]: View for a campaign the user has signed up for, but not reported back on
- `campaign/:id/pitch` [\[ref\]](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Campaign%20Presignup.png): View for a campaign the user has NOT yet signed up for
- `campaign/:id/reportbackform` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Reportback/Upload%20Reportback*.png)]: View for a campaign's reportback form screen in the reportback process

##### Reportback

- `reportback-item/:id` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/Solo%20Reportback.png)]

##### Hub

- `user-profile/self` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Hub/Hub*.png)]: User is viewing their own Hub screen
- `user-profile/:id` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Hub/Public%20Hub*.png)]: User is viewing the Hub of a different user
- `settings` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Settings/Settings.png)]: Settings screen

##### Onboarding / Login

- `onboarding-first` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/Actions*.png)]
- `onboarding-second` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/Invites*.png)]
- `user-connect` [[ref]()]
- `user-login` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/DS%20Sign%20In*.png)]
- `user-register` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Onboarding/Account%20Creation*.png)]

##### Error
- `epic-fail` [[ref](https://github.com/DoSomething/product/blob/master/LetsDoThis/Screens/Discovery/No%20Connection.png)]

#### Events

Events listed below will be formatted as `Category.Action.Label`. `Label` is optional so will sometimes be left blank.

##### Account Actions

- `account.forgot password` - clicks on forgot password
- `account.tap avatar button` - user clicks on the avatar button on the register screen
- `account.provide mobile number` - user provides mobile # on the register screen

##### Campaign Actions

- `campaign.submit signup.:campaign_id` - submits campaign sign up for campaign `:campaign_id`
- `campaign.submit reportback.:campaign_id` - submits campaign reportback for campaign `:campaign_id`

##### User Behavior

- `behavior.load more photos` - user loads more photos than the preset (not implemented in iOS)
- `behavior.expand campaign cell:campaign_id` - user expands campaign cell
- `behavior.collapse campaign cell:campaign_id` - user collapses campaign cell (note that we're only tracking when the user deliberately taps on a campaign cell to collapse it, **not** when a user opens cell A, scrolls down, and opens cell B, *automatically* collapsing cell A.)
- `behavior.share photo` - user shares photo
- `behavior.log out` - user logs out
- `behavior.tap on feedback form` - taps on feedback form
- `behavior.tap on ideas form` - taps on the UGC ideas form
- `behavior.tap on privacy policy` - taps on privacy policy
- `behavior.tap on review app button` - taps on review app in app store button 
- `behavior.tap on notif switch` - taps on notifications switch in Settings

## Secret Values

Values for API keys and Facebook App secrets are documented in this private repo: https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This