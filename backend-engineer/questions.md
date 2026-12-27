# Backend Engineer — Common Interview Questions

The questions interviewers ask most often in Backend Engineer interviews, grouped by topic.
Practice answering each one **out loud in English** in 1–2 minutes.

---

## 1. Introduction & Behavioral

1. Tell me about yourself.
2. Walk me through a project you're proud of. What was your role?
3. What's the most difficult bug you've ever fixed? How did you find it?
4. Tell me about a time you disagreed with a teammate or tech lead. How did you handle it?
5. Tell me about a time you made a mistake in production. What did you learn?
6. How do you handle tight deadlines or changing requirements?
7. How do you give and receive code review feedback?
8. Why do you want to leave your current job? / Why do you want to join us?
9. Where do you see yourself in 3–5 years?
10. Do you have any questions for us?

## 2. Programming Fundamentals & OOP

1. What are the four pillars of OOP? Give an example of each.
2. What's the difference between an interface and an abstract class?
3. Explain the SOLID principles.
4. What's the difference between composition and inheritance? When do you prefer composition?
5. What is dependency injection, and why is it useful?
6. Explain the difference between a process and a thread.
7. What is a race condition? How do you prevent it?
8. What is a deadlock? What are the conditions for it to happen?
9. Explain synchronous vs asynchronous vs parallel execution.
10. What's the difference between stack and heap memory?
11. How does garbage collection work in your main language?
12. Which design patterns have you used? (Singleton, Factory, Strategy, Observer, Repository…)

## 3. Data Structures & Algorithms

1. What's the difference between an array and a linked list?
2. How does a hash map work internally? What happens on a collision?
3. Explain Big-O notation. What's the complexity of common operations on a hash map / sorted array / BST?
4. When would you use a queue vs a stack?
5. Reverse a linked list.
6. Find two numbers in an array that add up to a target (Two Sum).
7. Detect a cycle in a linked list.
8. Find the first non-repeating character in a string.
9. Implement an LRU cache.
10. Merge two sorted arrays / lists.

## 4. Databases & SQL

1. What's the difference between SQL and NoSQL databases? When would you choose each?
2. What are ACID properties?
3. Explain the transaction isolation levels and the problems they solve (dirty read, non-repeatable read, phantom read).
4. What is an index? How does a B-tree index work? When can an index make things slower?
5. What's the difference between a clustered and a non-clustered index?
6. What is a composite index, and why does column order matter?
7. Explain the different types of JOIN.
8. What's the difference between `WHERE` and `HAVING`?
9. What is normalization? When would you denormalize?
10. What is the N+1 query problem, and how do you fix it?
11. How do you find and optimize a slow query? (`EXPLAIN`, indexes, query rewrite…)
12. Optimistic locking vs pessimistic locking — what's the difference?
13. Write a query to find the second highest salary / top N per group.
14. How do you run a database migration safely with zero downtime?

## 5. APIs & Web

1. What happens when you type a URL into the browser and press Enter?
2. What are the principles of a RESTful API?
3. Explain the common HTTP methods. Which ones are idempotent?
4. Explain common HTTP status codes (200, 201, 204, 301, 400, 401, 403, 404, 409, 429, 500, 502, 503).
5. What's the difference between PUT and PATCH?
6. REST vs GraphQL vs gRPC — pros and cons?
7. How do you version an API?
8. How do you design pagination? Offset vs cursor-based pagination?
9. What is idempotency, and how do you make a payment API idempotent?
10. What is CORS?
11. HTTP vs HTTPS — how does TLS work at a high level?
12. What are WebSockets? When would you use them instead of polling?

## 6. Authentication & Security

1. What's the difference between authentication and authorization?
2. Session-based auth vs token-based (JWT) auth — pros and cons?
3. How does JWT work? How do you revoke a JWT?
4. Explain the OAuth 2.0 flow (Authorization Code).
5. How do you store passwords securely? (hashing, salt, bcrypt/argon2)
6. What is SQL injection, and how do you prevent it?
7. What are XSS and CSRF? How do you prevent them?
8. How do you implement rate limiting?
9. How do you manage secrets (API keys, DB passwords) in an application?

## 7. Caching, Messaging & Performance

1. Why do we use caching? Where can you cache (client, CDN, app, DB)?
2. Explain cache strategies: cache-aside, write-through, write-back.
3. How do you handle cache invalidation?
4. What are cache stampede / cache penetration / cache avalanche, and how do you prevent them?
5. Redis vs Memcached?
6. Why use a message queue? Give a real use case.
7. Kafka vs RabbitMQ — what's the difference?
8. What are at-most-once, at-least-once, and exactly-once delivery?
9. How do you handle a message that keeps failing? (retry, backoff, dead-letter queue)
10. Your API is slow. How do you investigate it step by step?

## 8. System Design & Architecture

1. Monolith vs microservices — pros, cons, and when to choose each.
2. How do services communicate in a microservices system? (sync vs async)
3. What is the CAP theorem?
4. Horizontal vs vertical scaling?
5. How does a load balancer work? What algorithms does it use?
6. What is database sharding? What is replication? (master–slave, read replicas)
7. How do you handle distributed transactions? (Saga pattern, 2PC, outbox pattern)
8. What is eventual consistency?
9. What is a circuit breaker? Why do we need it?
10. What is an API gateway?
11. Design a URL shortener (like bit.ly).
12. Design a rate limiter.
13. Design a notification system (email, SMS, push).
14. Design a chat application.
15. Design a news feed / timeline.

## 9. Testing, Code Quality & Ops Awareness

1. What's the difference between unit, integration, and end-to-end tests?
2. What's the testing pyramid?
3. How do you mock external dependencies in tests?
4. What is TDD? Do you use it?
5. What makes code "clean" to you?
6. How do you handle logging and error handling in a backend service?
7. What metrics do you monitor for a backend service? (latency, error rate, throughput…)
8. How do you deploy your service? Have you used Docker / CI/CD?
9. A production incident happens at 2 AM. What do you do?
