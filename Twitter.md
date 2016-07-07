With the merge of [this PR](https://github.com/OpenCollective/opencollective-api/pull/450), two types of tweets can be sent on behalf of a collective:
- thank a backer/sponsor after they donate, if their Twitter account is known
- thank all backers/sponsors on the first day of each month (mentioning those whose Twitter is known)

To enable for a collective:

1. connect the collective's Twitter account through https://opencollective.com/:slug/connect/twitter (change `:slug` accordingly
2. Add an entry to `opencollective-api` `Notifications` table (*)
3. if the default Twitter templates need to be changed, add them to the `Group`'s `settings` JSON object in database. The monthly tweet takes two versions, singular and plural. E.g `twitterTemplates: {"group.monthly":{"singular":"#2 thanks for backing us!", "plural":"We have #1 awesome backers! #2"},"group.transaction.created":"#1 thanks for donating!"}`.

(*)
```
INSERT INTO "Notifications" (
  "GroupId",
  channel,
  type,
  active)
VALUES ((SELECT id from "Groups" where slug = '<group slug>'),
        'twitter',
        '<type: see note below>',
        true);
```

`type` (would actually be more properly named `activity`) can be:

- `group.monthly` ([see code](https://github.com/OpenCollective/opencollective-api/blob/master/server/constants/activities.js#L22))
- `group.transaction.created` ([see code](https://github.com/OpenCollective/opencollective-api/blob/master/server/constants/activities.js#L15))
- or 'all' ([see code](https://github.com/OpenCollective/opencollective-api/blob/master/server/constants/activities.js#L6)) to send for both of the above