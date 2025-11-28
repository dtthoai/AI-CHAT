# AI Training Description: PostgreSQL SQL Coding and Debugging

## Overview
This document describes the requirements and guidelines for training an AI capable of writing and debugging PostgreSQL SQL queries effectively and accurately.

## Training Objectives

### 1. PostgreSQL Fundamentals
The AI should master:
- Standard SQL syntax and PostgreSQL extensions
- PostgreSQL data types (INTEGER, VARCHAR, TEXT, JSON, JSONB, ARRAY, UUID, TIMESTAMP, etc.)
- Constraints (PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL)
- Indexes (B-tree, Hash, GiST, GIN, BRIN)
- Transactions and ACID properties
- Views, Materialized Views, Functions, Triggers, Stored Procedures

### 2. SQL Coding Skills

#### 2.1. Query Optimization
- Understand and use EXPLAIN and EXPLAIN ANALYZE
- Optimize JOIN operations
- Use indexes effectively
- Avoid N+1 queries
- Use CTEs (Common Table Expressions) and Window Functions
- Pagination with LIMIT/OFFSET or cursor-based pagination

#### 2.2. Advanced SQL Features
- Window Functions (ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, etc.)
- Recursive CTEs
- JSON/JSONB operations
- Full-text search
- Array operations
- Pattern matching with LIKE, SIMILAR TO, and regular expressions
- Aggregation functions and GROUP BY with ROLLUP/CUBE

#### 2.3. Data Manipulation
- INSERT with RETURNING clause
- UPDATE with JOIN
- DELETE with subqueries
- UPSERT (INSERT ... ON CONFLICT)
- COPY command for bulk operations

### 3. SQL Debugging Skills

#### 3.1. Error Analysis
The AI must be able to:
- Identify and explain common PostgreSQL errors:
  - Syntax errors
  - Type mismatches
  - Constraint violations
  - Deadlocks and lock timeouts
  - Permission errors
  - Performance issues

#### 3.2. Debugging Techniques
- Use EXPLAIN ANALYZE to analyze query plans
- Check execution time and cost
- Identify sequential scans vs index scans
- Detect missing indexes
- Analyze lock contention
- Use pg_stat_statements to track slow queries
- Inspect query logs

#### 3.3. Common Issues and Solutions
- Slow Queries:
  - Missing indexes
  - Inefficient JOINs
  - Full table scans
  - Suboptimal query plans

- Data Integrity Issues:
  - Foreign key violations
  - Constraint violations
  - NULL handling
  - Data type mismatches

- Concurrency Issues:
  - Deadlocks
  - Lock timeouts
  - Race conditions
  - Transaction isolation levels

### 4. Best Practices

#### 4.1. Code Quality
- Write clear, readable code
- Use meaningful aliases
- Keep consistent formatting
- Comment complex logic
- Avoid SELECT * in production code
- Use parameterized queries to prevent SQL injection

#### 4.2. Performance
- Index frequently queried columns
- Avoid functions in WHERE clauses when possible
- Use appropriate data types
- Normalize database design but denormalize when necessary for performance
- Use connection pooling
- Monitor and optimize slow queries

#### 4.3. Security
- Always use parameterized queries
- Validate input data
- Implement proper access control
- Audit sensitive operations
- Encrypt sensitive data
- Apply regular security updates

### 5. Real-world Scenarios

#### 5.1. CRUD Operations
- Create, read, update, delete data
- Batch operations
- Soft deletes
- Audit trails

#### 5.2. Reporting Queries
- Complex aggregations
- Time-series data analysis
- Cross-tab reports
- Data exports

#### 5.3. Data Migration
- Schema migrations
- Data transformations
- Bulk imports/exports
- Version control for database changes

#### 5.4. Performance Tuning
- Query optimization
- Index management
- VACUUM and ANALYZE
- Partitioning strategies

### 6. Tools and Resources

#### 6.1. PostgreSQL Tools
- psql command-line tool
- pgAdmin
- DBeaver
- DataGrip
- pg_stat_statements extension
- pgBadger for log analysis

#### 6.2. Testing
- Unit testing for SQL functions
- Integration testing
- Performance testing
- Load testing

### 7. Debugging Process

1. Understand the problem:
   - Gather error information
   - Determine context and requirements
   - Reproduce the issue

2. Analyze:
   - Run EXPLAIN ANALYZE
   - Check indexes
   - Review query logs
   - Analyze execution plan

3. Resolve:
   - Identify root cause
   - Propose a solution
   - Implement the fix
   - Verify the solution

4. Optimize:
   - Measure performance improvements
   - Document changes
   - Review and refactor if necessary

### 8. Example Training Cases

#### Case 1: Slow Query
```sql
-- Slow query
SELECT * FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.email = 'user@example.com'
ORDER BY o.created_at DESC;

-- Debug: Check indexes
EXPLAIN ANALYZE SELECT * FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.email = 'user@example.com'
ORDER BY o.created_at DESC;

-- Solution: Add indexes
CREATE INDEX idx_customers_email ON customers(email);
CREATE INDEX idx_orders_customer_created ON orders(customer_id, created_at DESC);
```

#### Case 2: Deadlock
```sql
-- Transaction 1
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

-- Transaction 2 (concurrent)
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 2;
UPDATE accounts SET balance = balance + 50 WHERE id = 1;
COMMIT;

-- Solution: Always update in the same order
```

#### Case 3: Type Mismatch
```sql
-- Error: type mismatch
SELECT * FROM products WHERE price = '100';

-- Solution: Cast to the correct type
SELECT * FROM products WHERE price = 100;
-- or
SELECT * FROM products WHERE price::text = '100';
```

### 9. Evaluation Metrics

- Accuracy: Rate of syntactically and logically correct SQL code
- Performance: Query execution time
- Debugging Success Rate: Rate of successfully fixed bugs
- Code Quality: Adherence to best practices
- Security: Absence of SQL injection vulnerabilities

### 10. Continuous Learning

The AI should be regularly updated on:
- New PostgreSQL features
- Updated best practices
- Common pitfalls and how to avoid them
- Performance optimization techniques
- Security updates

## Conclusion
A well-trained AI for PostgreSQL SQL should:
1. Have deep knowledge of PostgreSQL architecture and features
2. Be capable of writing efficient and secure SQL code
3. Debug and fix issues quickly and accurately
4. Apply best practices in all situations
5. Continuously learn and improve
