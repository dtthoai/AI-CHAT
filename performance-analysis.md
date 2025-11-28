# Performance Analysis: api.get_stock_availability()

## Function Overview
This function calculates stock availability for services based on multiple filters, including date, reseller, area, service type, and privacy settings. It combines capacity data from seasons and exceptions with actual usage to determine availability.

---

## Critical Performance Issues

### 1. **CROSS JOIN Creating Cartesian Product** ⚠️ HIGH IMPACT
```sql
summary AS (
    SELECT ...
    FROM target_services svc
    CROSS JOIN all_time_slices ts
    LEFT JOIN final_capacity fc ...
)
```

**Problem**: 
- If there are 100 services and 20 time slices, this creates 2,000 rows
- Then LEFT JOIN with final_capacity on potentially missing matches
- The MIN(fc.available) aggregation processes many NULL values

**Impact**: Exponential growth with more services/time slices

**Solutions**:
- Replace CROSS JOIN with INNER JOIN on final_capacity first
- Only generate combinations that have actual capacity data
- Add time slices with NULL capacity only if needed for display

---

### 2. **Recursive CTE Performance** ⚠️ HIGH IMPACT
```sql
scope_family AS (
    WITH RECURSIVE sf AS (
        SELECT cs.service_id, cs.scope_id, cs.scope_id AS root_scope_id, s2.parent_id
        FROM svc_scopes cs
        JOIN cap.capacity_scopes s2 ON s2.id = cs.scope_id
        UNION ALL
        SELECT sf.service_id, sf.scope_id, sf.root_scope_id, p.parent_id
        FROM sf
        JOIN cap.capacity_scopes p ON p.id = sf.parent_id
    )
    SELECT DISTINCT service_id, scope_id, root_scope_id
    FROM sf
)
```

**Problems**:
- Recursive traversal for every service
- DISTINCT at the end processes duplicates
- No depth limit (could traverse deep hierarchies)

**Solutions**:
- Pre-materialize scope hierarchies in a separate table
- Add depth limit: `WHERE depth < 10`
- Consider using ltree or materialized path pattern
- Cache scope family relationships

---

### 3. **Excessive DISTINCT Operations** ⚠️ MEDIUM IMPACT
```sql
target_services AS (SELECT DISTINCT ...)
all_time_slices AS (SELECT DISTINCT ...)
svc_scopes AS (SELECT DISTINCT ...)
```

**Problems**:
- DISTINCT requires sorting/hashing
- Often used when JOIN conditions create duplicates
- May indicate schema/join issues

**Solutions**:
- Review if DISTINCT is truly needed in each CTE
- Fix underlying JOIN conditions that create duplicates
- Use GROUP BY with aggregates when appropriate
- Check if view_reseller_services_distinct already handles deduplication

---

### 4. **Subquery in WHERE Clause** ⚠️ MEDIUM IMPACT
```sql
used_cap AS (
    SELECT ...
    WHERE ss2.service_id IN (SELECT service_id FROM target_services)
      AND COALESCE(j.override_job_date, j.job_date)::date = p_date
      AND j.status NOT IN (300, 400)
    ...
)
```

**Problems**:
- IN (subquery) can be less efficient than JOIN
- COALESCE in WHERE prevents index usage on job_date
- Type casting ::date on every row

**Solutions**:
- Replace with INNER JOIN to target_services
- Create computed column for effective_job_date with index
- Or create functional index on COALESCE(override_job_date, job_date)::date

---

### 5. **ILIKE Pattern Matching** ⚠️ LOW-MEDIUM IMPACT
```sql
CASE 
    WHEN s.name ILIKE 'Altour%' THEN 'Altour'
    WHEN s.name ILIKE 'Custom%' THEN 'Custom'
    ELSE s.name
END AS service_name
```

**Problems**:
- ILIKE is case-insensitive (slower than LIKE)
- Cannot use regular indexes
- Executed for every service row

**Solutions**:
- Use LIKE instead if data is consistently cased
- Create expression index: `CREATE INDEX ON services (lower(name) text_pattern_ops)`
- Consider adding a service_category column
- Or use: `s.name ~* '^(Altour|Custom)'` with single regex

---

### 6. **Multiple FULL/LEFT JOINs** ⚠️ MEDIUM IMPACT
```sql
effective_cap AS (
    SELECT 
        COALESCE(ec.service_id, sc.service_id) AS service_id,
        COALESCE(ec.time_slice_id, sc.time_slice_id) AS time_slice_id,
        COALESCE(ec.exception_capacity, sc.capacity, 0) AS capacity
    FROM season_cap sc
    FULL JOIN exception_cap ec ...
)
```

**Problems**:
- FULL JOIN is expensive (combines LEFT + RIGHT JOIN)
- Multiple COALESCE operations
- May generate many NULL-padded rows

**Solutions**:
- Use UNION ALL instead of FULL JOIN when appropriate:
```sql
effective_cap AS (
    SELECT service_id, time_slice_id, capacity FROM season_cap
    WHERE NOT EXISTS (
        SELECT 1 FROM exception_cap ec 
        WHERE ec.service_id = season_cap.service_id 
        AND ec.time_slice_id = season_cap.time_slice_id
    )
    UNION ALL
    SELECT service_id, time_slice_id, exception_capacity FROM exception_cap
)
```

---

### 7. **Date Extraction on Every Row** ⚠️ LOW IMPACT
```sql
WHERE ...
  AND css.weekday = EXTRACT(DOW FROM p_date)::smallint
```

**Problems**:
- Function called once but could be extracted to variable
- Minor optimization

**Solution**:
```sql
DECLARE
    p_weekday smallint;
BEGIN
    p_weekday := EXTRACT(DOW FROM p_date)::smallint;
    ...
    WHERE css.weekday = p_weekday
```

---

### 8. **Missing Index Recommendations** ⚠️ HIGH IMPACT

**Critical indexes needed**:
```sql
-- Jobs table (for used_cap CTE)
CREATE INDEX idx_jobs_offered_slice_date_status 
    ON public.jobs (offered_slice_id, job_date, status) 
    WHERE status NOT IN (300, 400);

CREATE INDEX idx_jobs_override_date_status 
    ON public.jobs (offered_slice_id, override_job_date, status) 
    WHERE override_job_date IS NOT NULL AND status NOT IN (300, 400);

-- Or functional index:
CREATE INDEX idx_jobs_effective_date 
    ON public.jobs (offered_slice_id, (COALESCE(override_job_date, job_date)::date), status)
    WHERE status NOT IN (300, 400);

-- Season checks
CREATE INDEX idx_seasons_date_range 
    ON cap.seasons (starts_on, ends_on) 
    WHERE ends_on IS NULL OR ends_on >= CURRENT_DATE;

-- Exception checks
CREATE INDEX idx_exceptions_date_range 
    ON cap.exceptions (starts_on, ends_on);

-- Scope hierarchy
CREATE INDEX idx_capacity_scopes_parent 
    ON cap.capacity_scopes (parent_id, id);
```

---

### 9. **CTE Materialization Strategy** ⚠️ MEDIUM IMPACT

**Problem**: PostgreSQL may or may not materialize CTEs optimally

**Solutions**:
- Use `MATERIALIZED` hint for CTEs that are referenced multiple times:
```sql
scope_family AS MATERIALIZED (...)
```
- Use `NOT MATERIALIZED` for CTEs that should be inlined:
```sql
target_services AS NOT MATERIALIZED (...)
```

**PostgreSQL 12+ optimization**:
```sql
WITH
target_services AS MATERIALIZED (SELECT DISTINCT ...),
scope_family AS MATERIALIZED (WITH RECURSIVE ...),
season_cap AS NOT MATERIALIZED (SELECT ...),
...
```

---

### 10. **Aggregation Performance** ⚠️ MEDIUM IMPACT
```sql
final_services AS (
    SELECT 
        ...
        jsonb_agg(
            jsonb_build_object(...)
            ORDER BY starts_at
        ) AS availability,
        CASE 
            WHEN MAX(available_capacity) > 0 THEN 'available'
            ELSE 'unavailable'
        END AS status
    FROM summary
    GROUP BY ...
)
```

**Problems**:
- Large JSONB aggregations can be memory-intensive
- Multiple aggregates (jsonb_agg, MAX) on same data

**Solutions**:
- Consider pagination/limiting results
- Filter unavailable services early if not needed
- Use array_agg with to_jsonb instead of jsonb_agg if faster

---

## Recommended Optimization Priority

### Phase 1: Quick Wins (Immediate)
1. ✅ Add missing indexes (especially on jobs table)
2. ✅ Extract EXTRACT(DOW FROM p_date) to variable
3. ✅ Replace IN (subquery) with JOIN in used_cap
4. ✅ Change ILIKE to LIKE if possible

### Phase 2: Structural Changes (1-2 days)
5. ✅ Optimize CROSS JOIN in summary CTE
6. ✅ Replace FULL JOIN with UNION ALL in effective_cap
7. ✅ Remove unnecessary DISTINCT operations
8. ✅ Add CTE materialization hints

### Phase 3: Architectural Changes (1 week)
9. ✅ Pre-materialize scope hierarchies
10. ✅ Add computed column for effective_job_date
11. ✅ Consider partitioning jobs table by date
12. ✅ Cache frequently accessed service availability

---

## Monitoring Recommendations

```sql
-- Check query execution plan
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) 
SELECT api.get_stock_availability('{"date": "2025-12-25", "reseller_id": 1}');

-- Identify slow CTEs
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, TIMING)
SELECT api.get_stock_availability('{"date": "2025-12-25", "reseller_id": 1}');

-- Check for sequential scans
SELECT * FROM pg_stat_user_tables WHERE seq_scan > 1000;

-- Monitor index usage
SELECT * FROM pg_stat_user_indexes WHERE idx_scan < 100;
```

---

## Estimated Performance Improvement

With all optimizations:
- **Expected improvement**: 60-80% reduction in execution time
- **Most impact from**:
  - Proper indexes: 40-50% improvement
  - CROSS JOIN optimization: 20-30% improvement
  - Recursive CTE caching: 10-20% improvement
  - Other optimizations: 5-10% improvement

**Baseline measurement needed**: Run EXPLAIN ANALYZE before changes to establish baseline.
