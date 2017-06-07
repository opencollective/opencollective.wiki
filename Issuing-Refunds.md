This page documents steps to refund a payment from a user.

## One-time donation
1. **Stripe:** Navigate to [Stripe Dashboard](dashboard.stripe.com), switch to a connected account, enter user's email to pull up their account.
2. Find the charge and hit 'refund'
3. **OC:** Find user's id based on email, navigate to `Transactions` table, find appropriate row and populate `deletedAt` column with today's date.
4. From `Transactions` row, find `DonationId`. 
5. Navigate to `Donations` table and populate row with `DonationId` from step 4 and populate `deletedAt` with today's date. 

## Recurring donations

### Refund only one of the payments
1. **Stripe:** Navigate to [Stripe Dashboard](dashboard.stripe.com), switch to a connected account, enter user's email to pull up their account.
2. Find the last charge of the amount and hit 'refund'
3. **OC:** Find user's id based on email, navigate to `Transactions` table, find appropriate row  and populate `deletedAt` column with today's date.

### Refund last payment and cancel all future payments
1. **Stripe:** Navigate to [Stripe Dashboard](dashboard.stripe.com), switch to a connected account, enter user's email to pull up their account.
2. Find the last charge of the amount and hit 'refund'
3. Find their customer page, look for subscriptions and cancel active subscription
4. **OC:** Find user's id based on email, navigate to `Transactions` table, find appropriate row  and populate `deletedAt` column with today's date.
5. From `Transaction` row, note `DonationId`.
6. Navigate to `Donations`, find appropriate row, and note `SubscriptionId`
7. Navigate to `Subscriptions`, find appropriate row with `SubscriptionId` from Step 6 and mark `isActive` as `false` and set `deactivatedAt` to today's date.

### Refund one payment (because they canceled and restarted subscription, so overpaid in a month)
1. **Stripe:** Navigate to [Stripe Dashboard](dashboard.stripe.com), switch to a connected account, enter user's email to pull up their account.
2. Find the charge and hit 'refund' 
3. **OC:** Find user's id based on email, navigate to `Transactions` table, find last row from the user with the amount and populate `deletedAt` column with today's date.

