# Hosts

id | slug
-- | ----
11004 | [/opensource](https://opencollective.com/opensource)
11049 | [/foundation](https://opencollective.com/foundation)
9804  | [/brussels](https://opencollective.com/brussels)
9807  | [/europe](https://opencollective.com/europe)
73495 | [/allforclimate](https://opencollective.com/allforclimate)

# Revenue

## Revenue per month (host fees)

```sql
SELECT 
  substring(cast(DATE_TRUNC('month', t."createdAt") as text) from 1 for 7) as month,
  -SUM("hostFeeInHostCurrency") / 100 as revenue FROM "Transactions" t
WHERE t."HostCollectiveId"=11004
  AND t.currency='USD'
  AND t."deletedAt" is null
  AND t.type = 'CREDIT'
GROUP BY month
ORDER BY month DESC
```

## Revenue per hosted collective for a given time range

```sql
SELECT concat('https://opencollective.com/', MAX(c.slug)) as collective, 
  to_char(date_trunc('week', max(c."createdAt")), 'YYYY-mm-dd') as "createdAt",
  count(distinct t."FromCollectiveId") as "backers",
  SUM("amount") / 100 as "total donations", SUM("amount") / 100 /12 as "monthly avg donations", 
  -SUM("hostFeeInHostCurrency") / 100 as "totalHostFees"
FROM "Transactions" t LEFT JOIN "Collectives" c ON c.id=t."CollectiveId"
WHERE t.type='CREDIT' 
  AND c."HostCollectiveId" = 9807 --- 9807 for /europe, 9804 for /brussels, 11049 for /foundation
  AND t."createdAt" >= '2019-01-01'
  AND t."createdAt" < '2020-01-01'
GROUP BY c.slug 
ORDER by "totalHostFees" DESC
```

# Backers

Top backers within a certain time frame.
Example with the host "Open Source Collective 501c6" (id: 11004) for 2018:

```sql
SELECT
  CONCAT('https://opencollective.com/', max(c.slug)) as "backer",
  SUM(amount) / 100 as "amount",
  max(t.currency) as "currency"
FROM "Transactions" t
LEFT JOIN "Collectives" c ON c.id=t."FromCollectiveId"
WHERE t.type='CREDIT'
  AND (t."HostCollectiveId"=11004)
  AND t."deletedAt" IS NULL
  AND t."createdAt" >= '2018-01-01'
  AND t."createdAt" < '2019-01-01'
GROUP BY t.currency, t."FromCollectiveId"
ORDER BY amount DESC
```

# Expenses
Get all the pending and approved expenses (not PAID) from all the collectives (example with the Open Source Collective Host (id 772))

For each expense, we show the balance available in the collective. Note that the amount of the expense does not include the payment processor fees (so an expense of $100 cannot be paid via PayPal if the balance of the collective is $100). Fees are usually 2.9% + $0.30 but could be higher for international payments.

```sql
WITH 
  collectives AS (
    SELECT c.id, c.slug, m."MemberCollectiveId" FROM "Collectives" c
    LEFT JOIN "Members" m ON m."CollectiveId"=c.id
    WHERE m."MemberCollectiveId"=9805 OR m."MemberCollectiveId" = 8674 or m."MemberCollectiveId" = 9807
  ),
  balances AS (
    SELECT "CollectiveId", sum("netAmountInCollectiveCurrency") / 100 as balance
    FROM "Transactions"
    WHERE "deletedAt" IS NULL
    GROUP BY "CollectiveId"
  )
SELECT 
  e."createdAt",
  c."MemberCollectiveId" as hostId, 
  CONCAT('https://opencollective.com/',c.slug,'/expenses') as collective,
  b.balance, e.description, e.amount / 100 as amount, e.currency,
  e.category, e.status, e.attachment, e."payoutMethod", e."privateMessage"
FROM "Expenses" e 
INNER JOIN collectives c ON c.id=e."CollectiveId"
LEFT JOIN "Users" u ON u.id=e."UserId"
LEFT JOIN balances b ON b."CollectiveId" = e."CollectiveId"
WHERE e.status IN ('PENDING', 'APPROVED') AND e."deletedAt" IS NULL
```

## US taxes: 1099
Get all people to whom a host paid more than $600 in a given year in given categories.
And get all the expenses from those people.

```sql
WITH "totalExpenses" AS (
  SELECT "UserId", (SUM(amount) / 100) as "totalAmount", string_agg(DISTINCT c.slug, ', ') as "collectives", e.currency, concat('https://opencollective.com/', max(c.slug), '/expenses/', max(e.id)) as "lastExpenseUrl"
  FROM "Expenses" e
  LEFT JOIN "Collectives" c ON e."CollectiveId" = c.id
  WHERE e."createdAt" >= '2018-01-01' AND e."createdAt" < '2019-01-01'
  AND e.currency = 'USD'
  AND e.status = 'PAID'
  AND e."deletedAt" is NULL
  AND c."HostCollectiveId" = 11004 -- Change this value (11004 Open Soure Collective 501c6, 11049 Open Collective Foundation 501c3, 8674 Open Collective Inc. host)
  GROUP BY "UserId", e.currency
 )
 
SELECT c.slug as "username", c.name as name, u.email, te."totalAmount" as "total paid out", te.currency, te.collectives, te."lastExpenseUrl"
FROM "totalExpenses" te
LEFT JOIN "Users" u ON u.id = te."UserId"
LEFT JOIN "Collectives" c ON c.id = u."CollectiveId"
WHERE te."totalAmount" > 600
ORDER BY "total paid out" DESC
```

## Hosts and collectives with currency mismatch 

```sql
SELECT
  count(*) as count, max(hc.slug) as "host", max(hc.id) as "HostCollectiveId",
  max(hc.currency) as "host.currency",
  max(c.slug) as "collective", max(c.currency) as "collective.currency",
  max(t.currency) as "transaction.currency",
  max(t."hostCurrency") as "transaction.hostCurrency",
  upper(t.data -> 'balanceTransaction' ->> 'currency') as "stripe.currency",
  min(t."createdAt") as "firstTransactionAt",
  max(t."createdAt") as "lastTransactionAt"
FROM "Transactions" t
LEFT JOIN "Collectives" hc ON hc.id=t."HostCollectiveId"
LEFT JOIN "Collectives" c ON c.id=t."CollectiveId"
WHERE t."hostCurrency" != hc.currency
  AND t."deletedAt" IS NULL
GROUP BY t."HostCollectiveId", t."CollectiveId", "stripe.currency"
ORDER BY count DESC
```

## Export email addresses of all the core contributors of the collectives you are hosting

```sql
with hosted_collectives AS (SELECT c.id, c.slug FROM "Members" m LEFT JOIN "Collectives" c ON m."CollectiveId" = c.id 
WHERE role = 'HOST'
  AND "MemberCollectiveId" = 73495
  AND m."deletedAt" IS NULL
  AND c."isActive" IS TRUE
)

SELECT string_agg(c.slug, ', ') as collective, max(mc.slug) as "admin", max(u.email) as email, max(u."lastLoginAt") as "last login"
FROM "Members" m 
LEFT JOIN "Collectives" c ON c.id = m."CollectiveId"
LEFT JOIN "Collectives" mc ON mc.id = m."MemberCollectiveId"
LEFT JOIN "Users" u ON u."CollectiveId" = mc.id

WHERE role = 'ADMIN'
  AND m."deletedAt" IS NULL
  AND m."CollectiveId" IN (SELECT id FROM hosted_collectives)
  AND mc.type = 'USER'
GROUP BY mc.id
```
