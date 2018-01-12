ALERT **This flow is broken ATM and we won't fix it in the short term. We would love to but have no bandwidth :(**

With the merge of [this PR](https://github.com/OpenCollective/opencollective-api/pull/450), two types of tweets can be sent on behalf of a collective:
- thank a backer/sponsor after they donate, if their Twitter account is known
- thank all backers/sponsors on the first day of each month (mentioning those whose Twitter is known)

To enable for a collective:

1. connect the collective's Twitter account through https://opencollective.com/:slug/connect/twitter (change `:slug` accordingly
2. after connecting Twitter, you will be redirected to https://opencollective.com/:slug/edit-twitter. Check the tweet types which should be enabled, edit the templates as needed, and submit.

## Manual config

Instead of step 2 above, info can be set up manually in `Group.settings` JSON object in database:

```
{
  // thank you message immediately when receiving donation
  thankDonationEnabled: true,
  thankDonation: '$backer thanks for backing us!',

  // thank you message to all backers on 1st day of the month
  monthlyThankDonationsEnabled: true,
  monthlyThankDonationsSingular: 'Thank you $backer for supporting our collective',
  monthlyThankDonationsPlural: 'Thanks to our $backerCount backers and sponsors $backerList for supporting our collective'
}
```