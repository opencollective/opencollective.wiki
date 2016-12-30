## Activity

### Active collectives per month

```sql
SELECT date_trunc('month', "createdAt") as "month", COUNT(DISTINCT("GroupId")) from "Transactions"
GROUP BY "month" ORDER BY "month"
```

## Revenue calcs

### Revenue and transaction splits by month with all currencies converted to USD

Note: the exchange rates are from March 11, 2016
```
with conversions as (select
    date_trunc('month', t."createdAt") as "givenMonth",
CASE 
    WHEN (t.currency = 'USD' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 1
    WHEN (t.currency = 'EUR' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 0.9
    WHEN (t.currency = 'MXN' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 17.7
    WHEN (t.currency = 'AUD' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 1.32
    WHEN (t.currency = 'CAD' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 1.3
    WHEN (t.currency = 'INR' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 66.97 
    WHEN (t.currency = 'SEK' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 8.34
    WHEN (t.currency = 'GBP' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t.amount / 0.71 
    ELSE 0 
END AS "amountInUSD",
CASE 
    WHEN (t.currency = 'USD' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 1
    WHEN (t.currency = 'EUR' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 0.9
    WHEN (t.currency = 'MXN' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 17.7
    WHEN (t.currency = 'AUD' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 1.32
    WHEN (t.currency = 'CAD' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 1.3
    WHEN (t.currency = 'INR' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 66.97 
    WHEN (t.currency = 'SEK' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 8.34
    WHEN (t.currency = 'GBP' AND t."platformFeeInTxnCurrency" > 0 AND t."PaymentMethodId" IS NOT NULL) 
        THEN t."platformFeeInTxnCurrency" / 0.71 
    ELSE 0 
END AS "platformFeeInUSD",
CASE 
    WHEN d."SubscriptionId" IS NOT NULL AND s."interval" like 'month%' THEN 1
    ELSE 0
END AS recurringMonthly,
CASE 
	WHEN d."SubscriptionId" is NOT NULL AND s."interval" like 'year%' THEN 1
	ELSE 0
END AS recurringAnnually,
CASE 
	WHEN d."SubscriptionId" is NOT NULL AND s."interval" like 'month%' AND date_trunc('month', t."createdAt") = date_trunc('month', s."activatedAt") THEN 1
	ELSE 0
END AS recurringMonthlyNew,
CASE 
	WHEN d."SubscriptionId" is NOT NULL AND s."interval" like 'month%' AND date_trunc('month', t."createdAt") > date_trunc('month', s."activatedAt") THEN 1
	ELSE 0
END AS recurringMonthlyOld,
CASE 
	WHEN d."SubscriptionId" is NULL THEN 1
	ELSE 0
END AS oneTimeDonations,
CASE 
    WHEN t.type = 'DONATION' THEN 'donation'
    WHEN t.type IS NULL THEN 'addfund'
    WHEN t.type = 'EXPENSE' THEN 'expense'
    WHEN t.type = 'payment' THEN 'donation'
    else 'unknown'
END AS type
FROM "Transactions" t
LEFT JOIN "Donations" d on t."DonationId" = d.id
LEFT JOIN "Subscriptions" s on d."SubscriptionId" = s.id
WHERE 
	t."deletedAt" IS NULL AND 
	t."createdAt" BETWEEN '2016/01/01' AND '2019/01/01' AND 
	d."deletedAt" IS NULL AND
	s."deletedAt" IS NULL)

SELECT 
    to_char("givenMonth", 'YYYY-mm') as "month", 
    SUM("amountInUSD")::DECIMAL(10,0)::money AS "totalDonationsInUSD", 
    (SUM("platformFeeInUSD")/100)::DECIMAL(10,0)::money AS "OCFeeInUSD", 
    SUM("amountInUSD" * recurringMonthly)::DECIMAL(10,0)::money AS "recurringMonthlyTotalDonationsInUSD",
    SUM("amountInUSD" * recurringMonthlyOld)::DECIMAL(10,0)::money AS "recurringMonthlyOldDonationsInUSD",
    SUM("amountInUSD" * recurringMonthlyNew)::DECIMAL(10,0)::money AS "recurringMonthlyNewDonationsInUSD",
    SUM("amountInUSD" * recurringAnnually)::DECIMAL(10,0)::money AS "recurringAnnualDonationsInUSD",
    SUM("amountInUSD" * oneTimeDonations)::DECIMAL(10,0)::money AS "oneTimeDonationsInUSD",
    COUNT(*) AS "numTransactions",
    SUM(CASE type WHEN 'donation' THEN 1 ELSE 0 END) as "numDonations",
    SUM(recurringMonthly) as "numRecurringMonthlyDonations",
    SUM(recurringMonthlyOld) as "numRecurringMonthlyOldDonations",
    SUM(recurringMonthlyNew) as "numRecurringMonthlyNewDonations",
    SUM(recurringAnnually) as "numRecurringAnnualDonations",
    SUM(CASE type WHEN 'addfund' THEN 1 ELSE 0 END) as "numAddedFunds",
    SUM(CASE type WHEN 'expense' THEN 1 ELSE 0 END) as "numExpensesApproved"

FROM conversions 
GROUP BY "givenMonth"
ORDER BY "givenMonth"


```

### Monthly gross revenue, split by currency
```sql
select 
	"currency",
	sum("amount") as "origAmount",
	date_trunc('month', "createdAt") as "givenMonth"
 from "Transactions"
 where "type" = 'DONATION' and "PaymentMethodId" is NOT NULL
 GROUP BY "currency", "givenMonth"
```

### Monthly gross revenue, split by recurring vs one-time
```sql
select 
    "currency",
    sum("amount") as "origAmount",
    date_trunc('month', "createdAt") as "givenMonth",
    case 
    	when "SubscriptionId" is Null THEN false
    	else true
    end as "recurring"
 from "Transactions"
 where "type" = 'DONATION' and "PaymentMethodId" is NOT NULL
 GROUP BY "currency", "givenMonth", "recurring"
```

## Fee-related calcs

### Fees by group by month for all donations. 

Note: it doesn't include expenses (yet).

```sql
select 
	t."GroupId",
	g."name",
	t."txnCurrency",
	sum(t."amount") as "origAmount",
	date_trunc('month', t."createdAt") as "givenMonth",
	cast(sum(t."platformFeeInTxnCurrency") as FLOAT)/100 as "platformFee",
	cast(sum(t."hostFeeInTxnCurrency") AS FLOAT)/100 as "hostFee",
	cast(sum(t."paymentProcessorFeeInTxnCurrency") AS FLOAT)/100 as "stripeFee",
	cast(sum(t."amountInTxnCurrency") as FLOAT)/100 as "totalDonationsInTxnCurrency",
	count(t."id") as "numDonations"
from "Transactions" t
LEFT JOIN "Groups" g on t."GroupId" = g."id"
where "type" = 'DONATION' and "txnCurrency" IS NOT NULL and "PaymentMethodId" is NOT NULL
GROUP By t."GroupId", g."name", t."txnCurrency", "givenMonth"
ORDER BY t."GroupId"
```

### Active collectives in a month and how much they paid in fees. 

You'll need to update the month start and end dates to run it for a particular month and update %name for different organizatons. 
```sql
select 
    t."GroupId",
    g."name",
    sum(t."amount") as "origAmount",
    cast(sum(t."platformFeeInTxnCurrency") as FLOAT)/100 as "platformFee",
    cast(sum(t."hostFeeInTxnCurrency") AS FLOAT)/100 as "hostFee",
    cast(sum(t."paymentProcessorFeeInTxnCurrency") AS FLOAT)/100 as "stripeFee",
    cast(sum(t."amountInTxnCurrency") as FLOAT)/100 as "totalDonationsInTxnCurrency",
    count(t."id") as "numDonations"
from "Transactions" t
LEFT JOIN "Groups" g on t."GroupId" = g."id"
where 
g."slug" like 'wwcode%' and 
t."createdAt" between '2016/05/01' and '2016/05/31'
GROUP By t."GroupId", g."name"
ORDER BY t."GroupId"
```

## Other

### Get members and hosts of a group
This is the query to get members and hosts per group 
```sql
SELECT 
        ug."UserId" as id,
        u."firstName" as "firstName",
        u."lastName" as "lastName",
        u.email as email,
        ug.role as role,
        g.slug as groupSlug,
        g.name as groupName,
        g.id as groupId
      FROM "UserGroups" ug
      LEFT JOIN "Users" u ON u.id = ug."UserId"
      LEFT JOIN "Groups" g on g.id = ug."GroupId"
      where ug."role" != 'BACKER';
```

### Get Backers (name, email, totalDonations, lastDonation) of a collective

```sql
    WITH constants AS (
      SELECT id FROM "Groups" WHERE slug='chsf'
    ), total_donations AS (
      SELECT
        max("UserId") as "UserId",
        SUM(amount) as amount,
        max("createdAt") as "lastDonationAt"
      FROM "Transactions" t
      WHERE t."GroupId" IN (SELECT id FROM constants) AND t.amount >= 0
      GROUP BY "UserId"
    )

    SELECT
      ug."UserId" as id,
      ug."createdAt" as "createdAt",
      td."lastDonationAt" as "lastDonation",
      u."firstName" as "firstName",
      u."lastName" as "lastName",
      u.email as email,
      ug.role as role,
      u.avatar as avatar,
      u.website as website,
      u."twitterHandle" as "twitterHandle",
      td.amount as "totalDonations"
    FROM "UserGroups" ug
    LEFT JOIN "Users" u ON u.id = ug."UserId"
    LEFT JOIN total_donations td ON td."UserId" = ug."UserId"
    WHERE ug."GroupId" IN (SELECT id FROM constants)
    AND ug."deletedAt" IS NULL
    ORDER BY "totalDonations" DESC, ug."createdAt" ASC
```

### Amount we are holding for collectives at any given moment

Change UserId to other hosts to find out for anyone else.

```sql
select  
	cast(COALESCE(sum(t."netAmountInGroupCurrency"), 0) as float)/100 as "hostBalance"
from "UserGroups" ug
left join "Transactions" t on t."GroupId" = ug."GroupId"

where (ug."UserId" = 40 or ug."UserId" = 772)
	and ug.role like 'HOST' 
	and ug."GroupId" not in (1, 7, 34) /* remove opencollective, tipbox and ispcwa (because it's negative) */
	and t."deletedAt" is null
```

### Estimate how many subscriptions are marked active but haven't had a transaction in last 30 days

```sql
with conversions as (select
    date_trunc('month', t."createdAt") as "givenMonth",
CASE 
    WHEN (t.currency = 'USD' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 1
    WHEN (t.currency = 'EUR' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 0.9
    WHEN (t.currency = 'MXN' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 17.7
    WHEN (t.currency = 'AUD' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 1.32
    WHEN (t.currency = 'CAD' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 1.3
    WHEN (t.currency = 'INR' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 66.97 
    WHEN (t.currency = 'SEK' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 8.34
    WHEN (t.currency = 'GBP' AND t.amount > 0 AND t."PaymentMethodId" IS NOT NULL) THEN t.amount / 0.71 
	ELSE 0 
END AS "amountInUSD",
CASE 
	WHEN d."SubscriptionId" IS NOT NULL THEN 1
	ELSE 0
END AS recurring,
CASE 
	WHEN t.type = 'DONATION' THEN 'donation'
	WHEN t.type IS NULL THEN 'addfund'
	WHEN t.type = 'EXPENSE' THEN 'expense'
	WHEN t.type = 'payment' THEN 'donation'
	else 'unknown'
END AS type
FROM "Transactions" t
LEFT JOIN "Donations" d on t."DonationId" = d.id
WHERE t."deletedAt" IS NULL and t."createdAt" BETWEEN '2016/01/01' and '2019/01/01')

SELECT 
	"givenMonth", 
	CAST(SUM("amountInUSD") AS DECIMAL(10,0)) AS "totalDonationsInUSD", 
	CAST(SUM("amountInUSD" * recurring) as DECIMAL(10,0)) AS "recurringDonationsInUSD",
	COUNT(*) AS "numTransactions",
	SUM(CASE type WHEN 'donation' THEN 1 ELSE 0 END) as "numDonations",
	SUM(recurring) as "numRecurringDonations",
	SUM(CASE type WHEN 'addfund' THEN 1 ELSE 0 END) as "numAddedFunds",
	SUM(CASE type WHEN 'expense' THEN 1 ELSE 0 END) as "numExpenses"
	

FROM conversions 
GROUP BY "givenMonth"
ORDER BY "givenMonth"
```

### Manually paying an expense
*WARNING: Don't run in production, unless you know what you are doing*

This query takes an expense that's approved with `paymentMethod` = 'manual' and approves it by adding a row in `Transactions` table. You'll still need to mark the status of expense as `PAID`
```sql
INSERT INTO "Transactions" (type, description, amount, currency, status, "createdAt", "updatedAt", "GroupId", "UserId", "netAmountInGroupCurrency", "ExpenseId")
Select 'EXPENSE', e.title, e.amount/-100, e.currency, 'REIMBURSED', '2016-12-07 00:00:00.86-05', '2016-12-07 00:00:00.86-05', e."GroupId", e."UserId", e.amount*-1, e.id from "Expenses" e
where e.id = [expense_ID]
and e.status = 'APPROVED'
and e."payoutMethod" = 'manual'
```