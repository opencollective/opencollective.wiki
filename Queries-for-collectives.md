# Stats

Number of donations and total donations per month per collective

```sql
SELECT 
  substring(cast(DATE_TRUNC('month', t."createdAt") as text) from 1 for 7) as month,
  MAX(g.slug) as collective,
  count(t.*) as "totalDonations", 
  SUM(t.amount)/100 as "totalDonationsAmount",
  (SUM(t.amount)/100)/count(t.*) as "avgDonation",
  MAX(g.currency) as "currency"
 
FROM "Transactions" t LEFT JOIN "Groups" g ON t."GroupId" = g.id 
WHERE type='DONATION' AND t."deletedAt" is NULL AND slug = 'preact' AND t."PaymentMethodId" IS NOT NULL
GROUP BY month
ORDER BY month ASC
```