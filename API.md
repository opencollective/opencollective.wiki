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