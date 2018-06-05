## Detect duplicate orders

This will return the orders coming from the same and to collective and same amount within the same minute
```sql
with res as (
  SELECT count(*) as count, "FromCollectiveId", "CollectiveId", "totalAmount", max(o."currency") as currency,
    substring(cast(DATE_TRUNC('minute', o."createdAt") as text) from 1 for 16) as minute
  FROM "Orders" o
  LEFT JOIN "Subscriptions" s ON o."SubscriptionId"=s.id
  WHERE s."isActive" IS TRUE AND o."deletedAt" IS NULL
  GROUP BY "FromCollectiveId", "CollectiveId", "totalAmount", "minute"
  ORDER BY count DESC
)
SELECT fc.slug, *
FROM res r
LEFT JOIN "Collectives" fc ON fc.id=r."FromCollectiveId"
WHERE count > 1 ORDER BY r.count DESC
```