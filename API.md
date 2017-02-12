This is still experimental. Please let us know what API end points you would like to have (join our slack: https://slack.opencollective.org)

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
