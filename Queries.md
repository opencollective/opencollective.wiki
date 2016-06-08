This is the query to get all the fees by group by month for all donations. Note: it doesn't include expenses (yet).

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

This is the query to get monthly gross revenue
```
select 
	"currency",
	sum("amount") as "origAmount",
	date_trunc('month', "createdAt") as "givenMonth"
 from "Transactions"
 where "type" = 'DONATION' and "PaymentMethodId" is NOT NULL
 GROUP BY "currency", "givenMonth"
```

This is the query to get monthly gross revenue split by recurring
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

This is the query to find out which collectives were active in a month and how much they paid in fees. update the month start and end dates to run it for a particular month and update %name for different organizatons. 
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