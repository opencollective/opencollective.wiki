## Get the breakdown of tickets sold

```sql
SELECT
    max(t.name) AS ticket,
    count(*) AS "total orders",
    sum(o.quantity) AS "total tickets",
    sum(o. "totalAmount") / 100 AS "total amount",
    sum(tr."paymentProcessorFeeInHostCurrency") / 100 as "payment processor fees",
    sum(tr."platformFeeInHostCurrency") / 100 as "platform fees",
    sum(tr."netAmountInCollectiveCurrency") / 100 as "net amount"
FROM
    "Orders" o
    LEFT JOIN "Tiers" t ON t.id = o. "TierId"
    LEFT JOIN "Transactions" tr ON tr. "OrderId" = o.id
WHERE
    o. "CollectiveId" = 506612
    AND o.status = 'PAID'
    AND 
      (tr.type IS NULL OR (tr.type = 'CREDIT' AND tr."CollectiveId" = o."CollectiveId"))
GROUP BY
    o. "TierId"
```