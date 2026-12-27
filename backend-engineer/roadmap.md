# Interview Roadmap — Backend Engineer

Nguồn câu hỏi: [`questions.md`](questions.md) — mỗi ngày ~10 câu, 12 ngày (10 ngày học + 2 ngày mock interview).

## Mục tiêu hằng ngày (30–40 phút)
- [ ] Đọc 10 câu hỏi của ngày, ghi ý chính bằng tiếng Anh dạng gạch đầu dòng — không viết cả bài (10 phút)
- [ ] Trả lời to từng câu trong 1–2 phút, ghi âm lại, nghe lại 2–3 câu (15 phút)
- [ ] Voice với AI: nhờ AI đóng vai interviewer, hỏi 2–3 câu khó nhất + câu hỏi follow-up (10–15 phút)
- [ ] Ghi câu trả lời tốt nhất + từ mới vào `daily-logs/YYYY-MM-DD.md` & `vocabulary.md`, `git commit` (3 phút)

> Mẹo: trả lời theo khung **Definition → How it works → Example from my project → Trade-off**.
> Câu behavioral dùng **STAR**: Situation → Task → Action → Result.

---

## Tiến độ

### Tuần 1

- [ ] **Ngày 1 — Introduction & Behavioral**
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

- [ ] **Ngày 2 — Programming Fundamentals & OOP**
  1. What are the four pillars of OOP? Give an example of each.
  2. What's the difference between an interface and an abstract class?
  3. Explain the SOLID principles.
  4. What's the difference between composition and inheritance? When do you prefer composition?
  5. What is dependency injection, and why is it useful?
  6. Explain the difference between a process and a thread.
  7. What is a race condition? How do you prevent it?
  8. What is a deadlock? What are the conditions for it to happen?
  9. Explain synchronous vs asynchronous vs parallel execution.
  10. Which design patterns have you used? (Singleton, Factory, Strategy, Observer, Repository…)
  - *Bonus:* stack vs heap memory; how garbage collection works in your main language.

- [ ] **Ngày 3 — Data Structures & Algorithms**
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
  - *Luyện nói:* với bài code, tập **"think out loud"** — nói hướng giải trước khi code.

- [ ] **Ngày 4 — Databases & SQL (1)**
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

- [ ] **Ngày 5 — Databases (2) & APIs (1)**
  1. How do you find and optimize a slow query? (`EXPLAIN`, indexes, query rewrite…)
  2. Optimistic locking vs pessimistic locking — what's the difference?
  3. Write a query to find the second highest salary / top N per group.
  4. How do you run a database migration safely with zero downtime?
  5. What happens when you type a URL into the browser and press Enter?
  6. What are the principles of a RESTful API?
  7. Explain the common HTTP methods. Which ones are idempotent?
  8. Explain common HTTP status codes (200, 201, 204, 301, 400, 401, 403, 404, 409, 429, 500, 502, 503).
  9. What's the difference between PUT and PATCH?
  10. REST vs GraphQL vs gRPC — pros and cons?

### Tuần 2

- [ ] **Ngày 6 — APIs (2) & Security (1)**
  1. How do you version an API?
  2. How do you design pagination? Offset vs cursor-based pagination?
  3. What is idempotency, and how do you make a payment API idempotent?
  4. What is CORS?
  5. HTTP vs HTTPS — how does TLS work at a high level?
  6. What are WebSockets? When would you use them instead of polling?
  7. What's the difference between authentication and authorization?
  8. Session-based auth vs token-based (JWT) auth — pros and cons?
  9. How does JWT work? How do you revoke a JWT?
  10. Explain the OAuth 2.0 flow (Authorization Code).

- [ ] **Ngày 7 — Security (2) & Caching (1)**
  1. How do you store passwords securely? (hashing, salt, bcrypt/argon2)
  2. What is SQL injection, and how do you prevent it?
  3. What are XSS and CSRF? How do you prevent them?
  4. How do you implement rate limiting?
  5. How do you manage secrets (API keys, DB passwords) in an application?
  6. Why do we use caching? Where can you cache (client, CDN, app, DB)?
  7. Explain cache strategies: cache-aside, write-through, write-back.
  8. How do you handle cache invalidation?
  9. What are cache stampede / cache penetration / cache avalanche, and how do you prevent them?
  10. Redis vs Memcached?

- [ ] **Ngày 8 — Messaging, Performance & Architecture (1)**
  1. Why use a message queue? Give a real use case.
  2. Kafka vs RabbitMQ — what's the difference?
  3. What are at-most-once, at-least-once, and exactly-once delivery?
  4. How do you handle a message that keeps failing? (retry, backoff, dead-letter queue)
  5. Your API is slow. How do you investigate it step by step?
  6. Monolith vs microservices — pros, cons, and when to choose each.
  7. How do services communicate in a microservices system? (sync vs async)
  8. What is the CAP theorem?
  9. Horizontal vs vertical scaling?
  10. How does a load balancer work? What algorithms does it use?

- [ ] **Ngày 9 — Architecture (2) & Testing / Ops**
  1. What is database sharding? What is replication? (master–slave, read replicas)
  2. How do you handle distributed transactions? (Saga pattern, 2PC, outbox pattern)
  3. What is eventual consistency?
  4. What is a circuit breaker? Why do we need it?
  5. What is an API gateway?
  6. What's the difference between unit, integration, and end-to-end tests? What's the testing pyramid?
  7. How do you mock external dependencies in tests? Do you use TDD?
  8. How do you handle logging and error handling in a backend service?
  9. What metrics do you monitor for a backend service? (latency, error rate, throughput…)
  10. A production incident happens at 2 AM. What do you do?
  - *Bonus:* What makes code "clean" to you? How do you deploy your service (Docker / CI/CD)?

- [ ] **Ngày 10 — System Design Problems**
  Mỗi bài 5–7 phút, nói theo thứ tự: **Requirements → Estimation → API → Data model → High-level design → Bottlenecks & trade-offs**.
  1. Design a URL shortener (like bit.ly).
  2. Design a rate limiter.
  3. Design a notification system (email, SMS, push).
  4. Design a chat application.
  5. Design a news feed / timeline.

### Ôn tập & Mock Interview

- [ ] **Ngày 11 — Mock Interview 1 (45 phút):** nhờ AI làm interviewer, bốc ngẫu nhiên 3 câu behavioral + 5 câu technical + 1 bài system design. Ghi âm toàn bộ.
- [ ] **Ngày 12 — Mock Interview 2 + Review:** làm lại các câu đã đánh dấu "yếu" từ ngày 1–11, so sánh với bản ghi âm Ngày 11, ghi lại tiến bộ vào daily log.
