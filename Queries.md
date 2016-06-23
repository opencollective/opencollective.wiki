## Revenue calcs

### Revenue by month with all currencies converted to USD

Note: the exchange rates are from March 11, 2016
```
select 
    sum("amount") as "origAmount",
    date_trunc('month', "createdAt") as "givenMonth",
CASE 
	WHEN MAX(currency) = 'USD' THEN SUM(amount) / 1 
	WHEN MAX(currency) = 'EUR' THEN SUM(amount) / 0.9 
	WHEN MAX(currency) = 'GBP' THEN SUM(amount) / 0.71 
	WHEN MAX(currency) = 'MXN' THEN SUM(amount) / 17.7 
	WHEN MAX(currency) = 'SEK' THEN SUM(amount) / 8.34 
	WHEN MAX(currency) = 'AUD' THEN SUM(amount) / 1.32 
	WHEN MAX(currency) = 'INR' THEN SUM(amount) / 66.97 
	WHEN MAX(currency) = 'CAD' THEN SUM(amount) / 1.3
ELSE 0 END AS "amountInUSD" 
from "Transactions"
 where "type" = 'DONATION' and "PaymentMethodId" is NOT NULL
 GROUP BY "givenMonth"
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




