# Read Replica Quick Start Guide

## TL;DR

✅ **Already implemented**: All transaction, dispute, user, vault, referral, and contact models now automatically route queries to replicas.

## Using Read Replicas in Your Code

### Option 1: Smart Routing (Auto-Detection) - Recommended
For new code or when you don't want to think about read vs write:

```typescript
import { querySmart } from "../config/database";

// This will automatically detect the query type and route appropriately
const result = await querySmart("SELECT * FROM transactions WHERE id = $1", [transactionId]);
const updated = await querySmart("UPDATE transactions SET status = $1 WHERE id = $2", [status, id]);
```

### Option 2: Explicit Routing - Recommended for Performance
When you know the query type:

```typescript
import { queryRead, queryWrite } from "../config/database";

// For SELECT queries - uses replica pool
const result = await queryRead("SELECT * FROM transactions WHERE id = $1", [transactionId]);

// For INSERT/UPDATE/DELETE - uses primary pool
await queryWrite("UPDATE transactions SET status = $1 WHERE id = $2", [status, id]);
```

### Option 3: Legacy - Use Pool Directly
For compatibility or complex queries with transactions:

```typescript
import { pool } from "../config/database";

// Works, but won't utilize replicas
const result = await pool.query("SELECT * FROM transactions", []);

// For transactions
const client = await pool.connect();
try {
  await client.query('BEGIN');
  // ... multiple queries
  await client.query('COMMIT');
} finally {
  client.release();
}
```

## Environment Setup

### Development (No Replicas)
```bash
# Just set primary database
DATABASE_URL="postgresql://user:pass@localhost:5432/mobile_money"
```

### Production (With Replicas)
```bash
# Primary database
DATABASE_URL="postgresql://user:pass@primary.rds.amazonaws.com:5432/mobile_money"

# Replica databases (comma-separated)
READ_REPLICA_URL="postgresql://user:pass@read1.rds.amazonaws.com:5432/mobile_money,postgresql://user:pass@read2.rds.amazonaws.com:5432/mobile_money"
```

## What's Already Optimized

✅ **Transaction queries** (40+ methods)
- `findById()`, `list()`, `count()`, `findByTags()`, `findByMetadata()`, etc.

✅ **Dispute queries** (25+ methods)
- `findById()`, `findByIdWithDetails()`, `getEvidence()`, `generateReport()`, etc.

✅ **User queries**
- `findById()`, `getAuditHistory()`

✅ **Vault queries** (15+ methods)
- `findById()`, `findByUserId()`, `getVaultTransactions()`, `getUserBalanceSummary()`, etc.

✅ **Admin Reports**
- `GET /api/reports/reconciliation` - Now uses replica for heavy aggregations

## Testing Replica Routing

### Check if Replicas Are Being Used
```bash
# Enable slow query logging
export ENABLE_SLOW_QUERY_LOGGING=true
export SLOW_QUERY_THRESHOLD_MS=0  # Log all queries

# Run your queries - check logs for replica usage
npm run dev
```

### Manual Health Check
```bash
# Check replica health (requires admin auth)
curl -H "Authorization: Bearer <admin-token>" \
  http://localhost:3000/admin/health/replicas
```

Expected response:
```json
[
  { "url": "postgresql://replica1:...", "healthy": true },
  { "url": "postgresql://replica2:...", "healthy": false }
]
```

### Verify Failover
1. Stop a replica
2. Run a SELECT query
3. Check logs - should see warning about replica failure and fallback to primary
4. Query should still succeed

## Performance Tips

1. **Use `queryRead()` for heavy analytics queries** to keep them off the primary
2. **Replicas have slight lag** - typically 0-100ms behind primary
3. **If you need fresh data**, use `queryWrite()` even for SELECT (it queries primary)
4. **Add more replicas** if read load is high - they're round-robin balanced
5. **Monitor replica lag**: Check `pg_last_xact_replay_timestamp()` on replicas

## Troubleshooting

### Replicas Not Being Used
```bash
# Check environment variable
echo $READ_REPLICA_URL

# Check replica connectivity
psql $READ_REPLICA_URL -c "SELECT 1"

# Check logs for connection errors
grep "Read replica" app.log
```

### Queries Still Slow
```bash
# Check if query is actually hitting replica
# Enable debug logs
export DEBUG=*

# Compare query plans on replica vs primary
psql $READ_REPLICA_URL -c "EXPLAIN ANALYZE SELECT ..."
psql $DATABASE_URL -c "EXPLAIN ANALYZE SELECT ..."
```

### Stale Data Issues
- Replicas use streaming replication (WAL shipping)
- Lag is typically < 1 second
- If you need guarantees of fresh data, use `queryWrite()` which goes to primary
- For financial transactions, always verify on primary before committing

## Examples

### Model Implementation (Already Done)
```typescript
// In TransactionModel.findById()
async findById(id: string): Promise<Transaction | null> {
  // Uses replica for read operations
  const result = await queryRead<Transaction>(
    `SELECT * FROM transactions WHERE id = $1`,
    [id]
  );
  return mapTransactionRow(result.rows[0]);
}

// In TransactionModel.updateStatus()
async updateStatus(id: string, status: TransactionStatus): Promise<void> {
  // Uses primary for write operations
  await queryWrite(
    "UPDATE transactions SET status = $1, updated_at = CURRENT_TIMESTAMP WHERE id = $2",
    [status, id]
  );
}
```

### Service Implementation (New Code)
```typescript
// In a service that generates reports
async generateMonthlyReport(month: string) {
  // Heavy read - will use replica
  const result = await queryRead(`
    SELECT DATE_TRUNC('day', created_at) as date,
           COUNT(*) as count,
           SUM(amount) as total
    FROM transactions
    WHERE DATE_TRUNC('month', created_at) = DATE_TRUNC('month', $1::timestamp)
    GROUP BY DATE_TRUNC('day', created_at)
  `, [month]);
  
  return result.rows;
}
```

## Next Steps

1. **Monitor performance** - Check if replica usage improves query times
2. **Add metrics** - Instrument to track replica vs primary usage
3. **Optimize bottlenecks** - Add indexes on replica for slow queries
4. **Scale replicas** - Add more as load increases

## See Also

- [Full Documentation](./read-replica-routing.md)
- [Read Replica Setup Guide](https://www.postgresql.org/docs/current/warm-standby.html)
- [Database Configuration](../src/config/database.ts)
- [Read-Only Detector](../src/utils/readOnlyDetector.ts)
