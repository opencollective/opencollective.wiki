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