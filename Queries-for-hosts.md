Get all the transactions (donations and expenses) for all the WWCode collectives in 2016

```sql
SELECT g.slug, t."createdAt", t.tags, e.category, t."amount", t."currency", u."firstName", u."lastName", t."description", e.attachment, t."payoutMethod", t."txnCurrencyFxRate", CAST(t."netAmountInGroupCurrency" AS FLOAT) / 100 as "netAmount", CAST(t."hostFeeInTxnCurrency" AS FLOAT) / 100 as hostFee, CAST(t."paymentProcessorFeeInTxnCurrency" AS FLOAT) / 100 as processingFee, CAST(t."platformFeeInTxnCurrency" AS FLOAT) / 100 as "opencollectiveFee" FROM "Groups" g 
LEFT JOIN "Transactions" t ON t."GroupId" = g.id
LEFT JOIN "Expenses" e ON t."ExpenseId" = e.id
LEFT JOIN "Users" u ON t."UserId" = u.id
WHERE g.slug LIKE '%wwcode%' 
AND t."deletedAt" IS NULL
AND t."createdAt" >= '2016-01-01'AND t."createdAt" <= '2017-01-01'
```

Get all donors per collective in 2016 (for wwcode)

```sql
SELECT g.slug as collective, min(t."createdAt") "firstDonationAt", max(t."createdAt") "lastDonationAt", sum(t."amount") as "totalDonations", max(t."currency") as currency, max(u."firstName") as "firstName", max(u."lastName") as "lastName", max(u.email) as email 
FROM "Groups" g 
LEFT JOIN "Transactions" t ON t."GroupId" = g.id
LEFT JOIN "Users" u ON t."UserId" = u.id
WHERE g.slug LIKE '%wwcode%' 
AND t.amount > 0
AND (t.tags @> '{Donation}' OR t.tags IS NULL)
AND t."deletedAt" IS NULL
AND t."createdAt" >= '2016-01-01'AND t."createdAt" <= '2017-01-01'
GROUP BY u.id, g.slug
```

Compute total PayPal Fees:

```sql
SELECT count(*) as "transactionsCount", sum(t."amount") as "totalAmount", max(t."currency") as currency, (sum(t."amount") * 0.022 + count(*) * 0.3) as "paypalFeesForNonProfit" FROM "Groups" g 
LEFT JOIN "Transactions" t ON t."GroupId" = g.id
WHERE g.slug LIKE '%wwcode%' 
AND t."deletedAt" IS NULL
AND t.amount < 0
AND t."PaymentMethodId" IS NOT NULL
AND t."createdAt" >= '2016-01-01'AND t."createdAt" <= '2017-01-01'
GROUP BY t.currency
```