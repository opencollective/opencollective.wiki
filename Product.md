# Features

## Core functionalities

At its core, OpenCollective allows any community to collect and disburse money transparently.
The money is stored on the bank account of an host organization.

That includes: 
- Set up a page for a community with basic info (name, long and short description, image/video)
- Define multiple tiers of membership: e.g. free to be a member, $5/month to be a "backer", $250/month to be a "sponsor"
- Users should be able to pay by credit card (Stripe) or PayPal (we should also support other means of payment in the future, both online and offline)
- Submit an expense with a photo of the receipt or a PDF
- Approve the expense at least at the host level, ideally also at the collective level
- Approve donations above a certain threshold (i.e. collectives may want to approve sponsors)
- Provide an easy export to the host organization of all the transaction for accounting purposes.

## Other functionalities not yet developed

- **Posts**: any member of collective should be able to submit a post (for example to do a summary of the latest meetup, share pictures/videos, etc.). [More details about this feature](https://github.com/OpenCollective/OpenCollective/issues/4)

# 3rd party functionalities

We would love to explore how we can make it easy for 3rd parties to develop apps for OpenCollective. For example, it would be great to have a polling app to take decisions as a collective, or some analytics about usage and geographic distribution of members, etc. [Join the conversation](Platform)

# Plugins

We should also have some kind of a plugin architecture to make it easy to support different providers such as different local payment gateways, different messaging apps (bots), or different newsletter apps, etc. [Join the conversation](Plugins)