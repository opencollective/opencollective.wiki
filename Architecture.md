# Collectives

In Open Collective, every entity is a collective and can be accessed publicly via their unique slug `https://opencollective.com/:slug`.

A Collective can be of type: 
- **COLLECTIVE** e.g. [Webpack](https://opencollective.com/webpack)
- **EVENT** e.g. [BrusselsTogether Meetup 4](https://opencollective.com/brussels/together/events/meetup-4)
- **ORGANIZATION** e.g. [iDoneThis](https://opencollective.com/idonethis), [DigitalOcean](https://opencollective.com/digitalocean), etc.
- **USER** e.g. [xdamman](https://opencollective.com/xdamman)

# Members

A Member connects a User to a Collective. It can have multiple roles (one role per row):
- **HOST** legal holder of the bank account that holds the money on behalf of the collective
- **ADMIN** users who can approve expenses for the collective (aka core contributors)
- **MEMBER** aka contributors
- **BACKER** users who gave money to the collective
- **FOLLOWER** used atm for users interested in an event collective

# Orders

An Order is the intent to give or withdraw money from a Collective. It is created by a UserId on behalf of a collective (which can be their own UserCollective or any other Collective that they are a member of).

Attributes:

Attribute | Definition | Example
--------- | ---------- | --------
type | type of order | EXPENSE | DONATION
UserCollectiveId | User who created the order | /xdamman
FromCollectiveId | Source of the money | /digitalocean
ToCollectiveId | Destination of the money | /webpack
currency | currency of the ToCollectiveId | USD
amount | amount in cents | 10000
SubscriptionId | References recurring subscription |
status | status of the order | PENDING -> APPROVED|REJECTED -> PAID

# Transactions

A Transaction records money moving from one Collective to another Collective. There are 2 transactions per OrderId (double entry accounting). In this example, an individual (me) is giving €10 to [VeganizerBXL](https://opencollective.com/veganizerbxl) hosted by [BrusselsTogether Non Profit](https://opencollective.com/brusselstogether).

Attribute | Definition | Example
--------- | ---------- | --------
OrderId | References the order
FromCollectiveId | Source of the money (virtual account) | /xdamman
ToCollectiveId | Destination of the money (virtual account) | /veganizerbxl
PaymentMethodId | Payment method (e.g. if there wasn't enough funds in the FromCollectiveId) | 1 (US Visa)
FromHostId | Source of the money | /xdamman
ToHostId | Destination of the money | /brusselstogether
FromHostAmount | total amount in cents paid by the host of the FromCollectiveId in the currency of the host | 1150 ($11.50)
ToHostAmount | net amount in cents received by the host of the ToCollectiveId in the currency of the ToHostId | 946 (€10 - (2.9% + €0.25)
FromCollectiveAmount | total amount that increases/decreases the balance of the `FromCollectiveId` in the currency of the FromCollectiveId | 1150 ($11.50)
ToCollectiveAmount | total amount that increases/decreases the balance of the `ToCollectiveId` in the currency of the order | 841 (€10 - (2.9% + 0.25) - €0.50 host fee - €0.50 platform fee)
FromHostCurrency | currency of the FromHostId | USD
FromCollectiveCurrency | currency of the FromCollectiveId | USD
ToCollectiveCurrency | currency of the collective that receives the money | EUR
ToHostCurrency | currency of the order (currency of the ToCollectiveId) | EUR
fxrate | Foreign eXchange Rate from the currency of the order to the currency of the host of the FromCollectiveId | 0.87
hostFeesInHostCurrency | fees for the host in cents in the currency of the host (which might be different than the currency of the collective, e.g. WWCode (USD) and WWCode Berlin (EUR) | 50 (5% of €10)
paymentProcessorFeesInHostCurrency | fees for the payment processor in cents |
platformFeesInHostCurrency | fees for the platform (Open Collective) | 50 (5% of €10)

Note:
The Collective currency might be different than the Host Currency (both for the source "From" and the recipient "To"). The fxrate only takes into account the conversion between FromHostId to ToHostId.