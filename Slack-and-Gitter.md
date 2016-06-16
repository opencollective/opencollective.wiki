To receive OpenCollective notifications in your Slack or Gitter channel, set up a webhook and [send it to us](mailto:ops@opencollective.com?subject=slack%20integration), we'll add the hook to our platform.

## Slack webhook
- in Slack, select menu Apps & Integrations
- Click Build Your Own > (Something Just For My Team) Make a Custom Integration > Incoming WebHooks

![](http://cl.ly/0G2E1J2P3O0J/Screen%20Shot%202016-03-29%20at%208.54.06%20PM.png)

- Choose a channel name or create a new channel
- click Add Incoming WebHooks integration

## Gitter webhook
- Go to your room's integrations and click Open Collective
- copy the provided webhook URL and click Done

## Note to admins

The webhook can be added in the database `Notifications` table:
```
INSERT INTO "Notifications" (
  "GroupId",
  channel,
  type,
  active,
  "webhookUrl")
VALUES ((SELECT id from "Groups" where slug = '<group slug>'),
        '<channel: either slack or gitter',
        '<type: see note below>',
        true,
        '<webhook URL>');
```

`type` (would actually be more properly named `activity`) can be:
  - either `'all'` (*) to send notifications for all activities (group transaction created, payment received from Stripe, etc)
  - or some constant from https://github.com/OpenCollective/opencollective-api/blob/master/server/constants/activities.js to only send notifications for a specific activity

Note that some activities are not linked to any group and will therefore be ignored.

(*) see https://github.com/OpenCollective/opencollective-api/blob/master/server/constants/activities.js#L6