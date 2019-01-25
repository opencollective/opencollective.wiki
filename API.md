*This is still experimental. To discus what API end points you would like to have, join [our Slack](https://slack.opencollective.org).

# Redirect people to your website after a donation

See https://developer.opencollective.com/#/frontend/createOrder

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

First, you will need an access token for a user who is an admin (core contributor) for the collective. Log into the account, then open the browser debug console and run the following command:

```js
copy(window.localStorage.accessToken)
```

This will copy the access token for your account into your clipboard. You can then use this access token for accessing sensitive data (such as backer emails) in your requests.

Next you can run the following query using your access token in the header:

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