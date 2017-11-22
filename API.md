*This is still experimental. To discus what API end points you would like to have, join [our Slack](https://slack.opencollective.org).

# Redirect people to your website after a donation

You can create a custom URL to donate a specific amount (and frequency) using the "request money" feature on https://opencollective.com/:collective/donations (eg, https://opencollective.com/webpack/donations).

The resulting URL has the form of `https://opencollective.com/:collective/[donate|contribute|pay]/:amount/[:interval/]:description`
(note that you can use the verbs `donate`, `contribute` or `pay`)

You can append to that url a `redirect` parameter. That way, after the user donates money, they will be redirected to your URL and we will pass the `tsansactionuuid`.

E.g. https://opencollective.com/webpack/pay/6000/tshirt%20size%20M?redirect=https://webpack.js.org/callback

When you donate you will be redirected to https://webpack.js.org/callback?transactionuuid=4e7fb069-3488-4f21-9b69-cb9035b2bae9

Then you can call our API to get all the details about that transaction:

https://opencollective.com/webpack/transactions/4e7fb069-3488-4f21-9b69-cb9035b2bae9.json


# Get list of members

See also the export section when editing your collective (https://opencollective.com/:collective/edit#export)

`GET https://opencollective.com/:collective/members/[all|users|organizations].json`

E.g. https://opencollective.com/webpack/members/organizations.json

```json
[
  {
    "MemberId": 8764,
"createdAt": "2017-11-03 09:36",
"type": "ORGANIZATION",
"role": "BACKER",
"tier": "Backer",
"isActive": true,
"totalAmountDonated": 2,
"currency": "USD",
"lastTransactionAt": "2017-11-03 09:36",
"lastTransactionAmount": 2,
"profile": "https://opencollective.com/freegames661",
"name": "Freegames66",
"description": null,
"image": null,
"email": null,
"twitterHandle": "freegames66",
"website": "http://www.freegames66.com"
},
  ...
]
```

# Get list of collective users and their emails

First, get the token of a user who is an admin (core contributor) of a collective. After logging in, run this in the inspector: `copy(window.localStorage.accessToken)`. This will copy in you clipboard the access token for the current user.

Then you can run the following query with the token in the header:

```
curl -H "Authorization: Bearer [accessToken]" https://opencollective.com/api/groups/:collective/users
```

E.g. with the apitestuser: 

```
curl -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzY29wZSI6ImxvZ2luIiwiaWQiOjM5MzksImVtYWlsIjoiYXBpK3Rlc3R1c2VyQG9wZW5jb2xsZWN0aXZlLmNvbSIsImlhdCI6MTUwNzQ0NTg3OSwiZXhwIjoxNTEwMDM3ODc5LCJpc3MiOiJodHRwczovL2FwaS5vcGVuY29sbGVjdGl2ZS5jb20iLCJzdWIiOjM5Mzl9.sXyQvrOPPEnOoMAho_6_KtIGVwunAIK3_y9WRbyhNmI" https://opencollective.com/api/groups/testcollective/users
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