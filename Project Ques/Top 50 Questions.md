**

For each question, I'll follow this format:

1. Interview-ready answer – What you should say to the interviewer.
    
2. Detailed explanation – Explain every concept from beginner level.
    
3. Practical example – Relate it to your actual project.
    
4. Possible follow-up questions – What the interviewer might ask next.
    
5. Your turn – You'll answer, and I'll evaluate your response before moving forward.
    

# Complete list of 50 SDE-1 project interview questions

## Section 1: Ticket Booking System (Q1–Q20)

Highest priority

Architecture and backend fundamentals

1. Explain your complete Ticket Booking System architecture. Walk me through what happens when a user books a seat.
    
2. Why did you choose Java 21, Spring Boot and PostgreSQL? Why not Node.js and MongoDB?
    
3. What are the major entities in your database? Explain their relationships and schema design.
    
4. Explain the complete booking lifecycle. What are the different booking and seat statuses?
    
5. Why did you choose a modular monolith instead of microservices?
    

Concurrency and DBMS

6. What is a race condition? Explain how two users could book the same seat simultaneously.
    
7. What is optimistic locking? Explain how @Version works internally.
    
8. What is the difference between optimistic and pessimistic locking? Why did you choose optimistic locking?
    
9. What happens when 100 users try booking the same seat simultaneously?
    
10. What are ACID properties? How does your application use database transactions?
    
11. Explain database isolation levels. What is the difference between READ COMMITTED, REPEATABLE READ and SERIALIZABLE?
    
12. How do you ensure that booking multiple seats is atomic?
    
13. What is a database deadlock? How can you prevent it?
    
14. What is idempotency? How would you prevent duplicate bookings if a user sends the same request multiple times?
    
15. What happens if your application crashes immediately after the database transaction commits?
    

Redis and Kafka

16. Explain the cache-aside pattern. How have you implemented it using Redis?
    
17. What happens if Redis becomes unavailable? How do you prevent stale seat availability?
    
18. Why did you use Kafka instead of making synchronous payment and notification API calls?
    
19. Explain Kafka topics, partitions, offsets and consumer groups. How do they work in your application?
    
20. What happens if a Kafka consumer processes a message but crashes before committing its offset? How do you prevent duplicate payment processing?
    

## Section 2: Distributed Job Scheduler (Q21–Q32)

High priority

Architecture and Redis

21. Explain the complete architecture of your Distributed Job Scheduler. How does a job move from enqueueing to execution?
    
22. Why did you use Redis instead of PostgreSQL or Kafka as the primary job storage mechanism?
    
23. Why did you use Redis Lists for active jobs and Sorted Sets for delayed jobs?
    
24. What is the difference between immediate jobs and delayed jobs? How do you promote delayed jobs into the active queue?
    
25. What are the time complexities of Redis LPUSH, RPOP, ZADD and ZRANGEBYSCORE?
    

Concurrency and reliability

26. Why did you use Lua scripts in Redis? What does atomic execution mean?
    
27. What happens if a worker crashes after picking up a job but before completing it?
    
28. Explain your stuck-job recovery mechanism. How do you identify and requeue abandoned jobs?
    
29. What is at-least-once delivery? Why can a job execute more than once?
    
30. Explain exponential backoff with full jitter. Why is it better than retrying every fixed interval?
    
31. What is a Dead Letter Queue? When should a job be moved into it, and how would you replay it?
    
32. How do you control worker concurrency and prevent multiple workers from executing the same job simultaneously?
    

## Section 3: WordPopup – Chrome Extension (Q33–Q40)

High priority

Architecture and browser fundamentals

33. Explain WordPopup's complete architecture. What happens when a user selects a word on a webpage?
    
34. What is Chrome Manifest V3? Explain content scripts, background service workers and popup pages.
    
35. How do content scripts communicate with background service workers?
    
36. How do you capture selected text without interfering with the user's reading experience?
    

API, database and performance

37. Why did you choose Cloudflare Workers instead of a traditional Node.js backend?
    
38. What is Cloudflare D1? How is it different from Redis and PostgreSQL?
    
39. How do database indexes improve dictionary lookup performance? What happens when an index is missing?
    
40. How did you implement client-side caching and browser storage? How would you handle stale cached dictionary results?
    

## Section 4: Cross-Project Engineering and System Design (Q41–Q50)

Core engineering concepts

41. What is the difference between concurrency and parallelism? Give examples from your projects.
    
42. What is a distributed system? What challenges arise when multiple application instances share Redis, PostgreSQL or Kafka?
    
43. Explain synchronous versus asynchronous communication. When would you use REST APIs, Kafka or Redis?
    
44. What is eventual consistency? Explain using your booking and payment workflows.
    
45. What is the difference between authentication and authorization? Explain JWT authentication.
    

Scalability, testing and practical engineering

46. How would you implement rate limiting for your APIs? Explain token bucket and sliding window algorithms.
    
47. How would you implement logging, monitoring, health checks and distributed tracing across these projects?
    
48. How do you test concurrency and failure scenarios? Explain JUnit, Mockito, Testcontainers and load testing.
    
49. If you had to handle 1 million users, what would you change in each project's architecture?
    
50. What was your biggest technical challenge across these projects? What trade-offs did you make, and what would you improve if you rebuilt them?
    

