## Revenue calcs

### Revenue by month with all currencies converted to USD

Note: the exchange rates are from March 11, 2016
```
with conversions as (select
    date_trunc('month', "createdAt") as "givenMonth",
CASE 
	WHEN currency = 'USD' THEN amount / 1
	WHEN currency = 'EUR' THEN amount / 0.9
	WHEN currency = 'MXN' THEN amount / 17.7
	WHEN currency = 'AUD' THEN amount / 1.32
	WHEN currency = 'CAD' THEN amount / 1.3
	WHEN currency = 'INR' THEN amount / 66.97 
	WHEN currency = 'SEK' THEN amount / 8.34
	WHEN currency = 'GBP' THEN amount / 0.71 
ELSE 0 END AS "amountInUSD"
from "Transactions"
where "type" = 'DONATION' and "PaymentMethodId" is NOT NULL and "deletedAt" is null)
select "givenMonth", cast(sum("amountInUSD") as DECIMAL(10,0)) as "totalInUSD" from conversions 
GROUP BY "givenMonth"
ORDER BY "givenMonth"
```

### Monthly gross revenue, split by currency
```
select 
	"currency",
	sum("amount") as "origAmount",
	date_trunc('month', "createdAt") as "givenMonth"
 from "Transactions"
 where "type" = 'DONATION' and "PaymentMethodId" is NOT NULL
 GROUP BY "currency", "givenMonth"
```

### Monthly gross revenue, split by recurring vs one-time
```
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

```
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
```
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
```
SELECT 
        ug."UserId" as id,
        u.name as name,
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

### Get Backers (names & emails) of a group

```
SELECT u.id, u.name, u.email, ug."GroupId" from "UserGroups" ug
LEFT JOIN "Users" u on u.id = ug."UserId"
where "GroupId" = 57 and role like 'BACKER'
```

### Amount we are holding for collectives at any given moment

Change UserId to other hosts to find out for anyone else.

```
select  
	cast(COALESCE(sum(t."netAmountInGroupCurrency"), 0) as float)/100 as "hostBalance"
from "UserGroups" ug
left join "Transactions" t on t."GroupId" = ug."GroupId"

where (ug."UserId" = 40 or ug."UserId" = 772)
	and ug.role like 'HOST' 
	and ug."GroupId" not in (1, 7, 34) /* remove opencollective, tipbox and ispcwa (because it's negative) */
	and t."deletedAt" is null
```



