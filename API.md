This is still experimental. Please let us know what API end points you would like to have (join our slack: https://slack.opencollective.org)

# Redirect people to your website after a donation

You can create a custom URL to donate a specific amount (and frequency) using the "request money" feature on https://opencollective.com/:collective/donations, eg. https://opencollective.com/webpack/donations

The resulting URL has the form of `https://opencollective.com/:collective/[donate|contribute|pay]/:amount/[:interval/]:description`
(note that you can either use the verb `donate`, `contribute` or `pay`)

You can append to that url a `redirect` parameter. That way, after the user donates money, they will be redirected to your URL and we will pass the `tsansactionuuid`.

E.g. https://opencollective.com/webpack/pay/6000/tshirt%20size%20M?redirect=https://webpack.js.org/callback

When you donate you will be redirected to https://webpack.js.org/callback?transactionuuid=4e7fb069-3488-4f21-9b69-cb9035b2bae9

Then you can call our API to get all the details about that transaction:

https://opencollective.com/webpack/transactions/4e7fb069-3488-4f21-9b69-cb9035b2bae9.json


# Get the list of backers or sponsors

`GET https://opencollective.com/:collective/[backers|sponsors].json`

E.g. https://opencollective.com/webpack/sponsors.json

```json
[
  {
    "id": 1856,
    "createdAt": "2016-11-23T11:42:36.079Z",
    "name": "AngularClass ",
    "firstName": "AngularClass",
    "lastName": "",
    "username": "angularclass",
    "role": "BACKER",
    "avatar": "https://opencollective-production.s3-us-west-1.amazonaws.com/dbabfae0-bbfd-11e6-b952-43430287c362.png",
    "website": "http://angularclass.com",
    "twitterHandle": "AngularClass",
    "totalDonations": 150600, // in cents!
    "firstDonation": "2016-11-23T11:42:47.549Z",
    "lastDonation": "2017-02-06T22:46:52.532Z",
    "tier": "sponsor"
  },
  ...
]
```

# Get the list of users of a collective with their email addresses

First, get the token of a user who is an admin (core contributor) of a collective. After logging in, run this in the inspector: `copy(window.localStorage.accessToken)`. This will copy in you clipboard the access token for the current user.

Then you can run the following query with the token in the header:

```
curl -H "Authorization: Bearer [accessToken]" https://opencollective.com/api/groups/:collective/users
```

E.g. with the apitestuser: 

```
curl -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzY29wZSI6ImxvZ2luIiwiaWQiOjM5MzksImVtYWlsIjoiYXBpK3Rlc3R1c2VyQG9wZW5jb2xsZWN0aXZlLmNvbSIsImlhdCI6MTUwNDYxMDg5MCwiZXhwIjoxNTA3MjAyODkwLCJpc3MiOiJodHRwczovL2FwaS5vcGVuY29sbGVjdGl2ZS5jb20iLCJzdWIiOjM5Mzl9.Bm4VaPJhcq2TBI8uZnWIfbH7-c3Iz6MroleDU5PhdwQ" https://opencollective.com/api/groups/testcollective/users
```

This will return:
```json
[
  {
    "id": 3939,
    "createdAt": "2017-04-02T00:00:00.000Z",
    "name": "API test user",
    "firstName": "API",
    "lastName": "test user",
    "username": "apitestuser",
    "role": "MEMBER",
    "avatar": null,
    "website": null,
    "email": "api+testuser@opencollective.com",
    "twitterHandle": null,
    "totalDonations": null,
    "firstDonation": null,
    "lastDonation": null,
    "tier": "core contributor"
  },
  {
    ...
  }
]
```
