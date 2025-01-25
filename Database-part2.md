## Isolation level (@Transactioanl)

Here are the 4 standard database transaction isolation levels, from lowest to highest isolation:

1. Read Uncommitted
- Allows dirty reads (reading uncommitted changes)
- No protection against any concurrency issues

2. Read Committed 
- Prevents dirty reads
- Each query sees only committed data
- Default in many databases like PostgreSQL

3. Repeatable Read
- Prevents dirty and non-repeatable reads
- Same row returns same data in transaction
- May allow phantom reads

4. Serializable
- Highest isolation level
- Prevents all concurrency phenomena
- Transactions execute as if sequential
- Lowest performance due to strict locking

## @Transactional serves multiple purposes:

1. Atomicity (ACID):
```java
@Transactional
public void transferMoney() {
    account1.debit(100);
    account2.credit(100); // If this fails, debit is rolled back
}
```

2. Connection/Resource Management:
- Acquires and releases database connections
- Manages transaction boundaries
- Handles session context

3. Isolation Level Control:
```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void sensitiveOperation() {
    // Controls how concurrent transactions interact
}
```

4. Propagation Behavior:
```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void newTransaction() {
    // Forces new transaction even if called within existing one
}
```

5. Exception Handling:
```java
@Transactional(rollbackFor = CustomException.class)
public void operation() {
    // Specifies which exceptions trigger rollback
}
```

## General database questions

1. ### Can single db connection can make multiple request concurrently.

No, a single database connection cannot process multiple queries simultaneously. Each connection can only handle one query at a time. For concurrent queries, you need multiple connections from the connection pool:

```java
// Two concurrent requests
@Transactional
public void request1() {
    // Uses connection 1
    userRepository.findById(1);
}

@Transactional
public void request2() {
    // Uses connection 2
    userRepository.findById(2); 
}
```

This is why connection pools maintain multiple connections - to handle concurrent requests from different users.

2. ### Transaction Propagation

Transaction propagation controls how database transactions behave when one transactional method calls another. Here's why it matters:

Consider two database operations:
```java
@Transactional
void methodA() {
    saveCustomer();
    methodB(); // What happens to the transaction here?
}

@Transactional
void methodB() {
    saveOrder();
}
```

Without propagation rules, you'd face questions like:
- Should methodB run in methodA's transaction?
- Should it start a new transaction?
- What if methodA's transaction fails?

Propagation answers these questions:
- REQUIRED: methodB joins methodA's transaction
- REQUIRES_NEW: methodB starts fresh transaction
- SUPPORTS: methodB uses methodA's transaction if it exists
- MANDATORY: methodB must have a transaction from methodA

This ensures data consistency and proper transaction management across method calls.

3. ###   Are we using http or something else for db communication from spring boot.?

Database communication between Spring Boot and MySQL uses the MySQL Protocol, not HTTP. This is a TCP-based protocol specifically designed for client-server database communication.

The connection flow works like this:
1. Application opens TCP connection to MySQL's port (default 3306)
2. MySQL Protocol handles authentication
3. Commands/queries are sent via MySQL Protocol
4. JDBC driver (mysql-connector-j) translates between Java and MySQL Protocol
5. Results return through same protocol

Connection Example:
```java
spring.datasource.url=jdbc:mysql://localhost:3306/dbname
```
The "jdbc:mysql://" prefix indicates MySQL Protocol usage rather than HTTP.


4.### Comparing DB connection reuse and creation 

 Let's break down what happens when a connection is created:

TCP connection establishment (3-way handshake)
Database authentication
Session state initialization
Security context setup
Memory allocation both on application and database side

This process typically takes between 10-50 milliseconds, which might not seem like much, but it adds up significantly under load

Connection Acquisition Time:

Under 1ms: Excellent (reusing pooled connection)
1-5ms: Good (minimal contention)
5-10ms: Warning (pool saturation)


10ms: Critical (connection starvation)

