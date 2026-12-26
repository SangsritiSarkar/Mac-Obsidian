
now 1 question at a time. For each question, follow this format:

1. Interview-ready answer – What I should say to the interviewer.
    
2. Detailed explanation – Explain every concept from beginner level from scratch.
    
3. Practical example – Relate it to your actual project.
    
4. Possible follow-up questions – What the interviewer might ask next.
    
5. My turn – I'll answer, and you'll evaluate my response before moving forward in terms of quiz

# **Top 50 SDE-1 project interview questions**

## **Project 1: High-Concurrency Ticket Booking System**

### 18 Questions

Java · Spring Boot · PostgreSQL · Redis · Kafka

#### **Project fundamentals and architecture**

1. Explain your Ticket Booking System. What problem does it solve, and how does the entire system work?
    
2. Explain the architecture of your project. What are the different components, and how do they communicate?
    
3. Why did you choose Java 21 and Spring Boot for this project?
    
4. Explain the complete lifecycle of a ticket booking, from the moment a user requests a seat until the booking is confirmed.
    
5. What happens when two users try to book the same seat simultaneously?
    

**Concurrency and database management**

6. What is a race condition? How can it occur in your ticket booking system?
    
7. What is optimistic locking? How did you implement it in your project?
    
8. What is the difference between optimistic locking and pessimistic locking?
    
9. What is atomicity in database operations? How did you ensure atomic seat allocation?
    
10. What is a database transaction? Explain ACID properties with examples from your project.
    
11. What happens if a booking operation fails halfway through? How do you maintain consistent reservation state?
    
12. How did you prevent duplicate seat allocation?
    
13. What is the difference between process-level concurrency and thread-level concurrency?
    

**Redis and Kafka**

14. What is Redis, and why did you use it alongside PostgreSQL?
    
15. Explain the cache-aside pattern. How did you implement it for seat availability?
    
16. What is Apache Kafka, and why did you use it instead of performing payment and notification operations synchronously?
    
17. What happens when a Kafka consumer fails to process a message? Explain retries and dead-letter queues.
    
18. How would you handle duplicate Kafka messages to prevent duplicate payment processing?
    

## **Project 2: WordPopup – Instant Dictionary Chrome Extension**

### 16 Questions

TypeScript · React · WXT · Cloudflare Workers · D1

#### **Project fundamentals and architecture**

19. Explain your WordPopup project. What problem does it solve, and how does it work?
    
20. Explain the architecture of your Chrome extension. How do its frontend, backend API, and database interact?
    
21. How does a Chrome extension work? What are its different components?
    
22. How do you detect a selected word on a webpage and display its dictionary definition without interrupting the reading experience?
    
23. What is the difference between a Chrome extension and a normal web application?
    
24. Why did you use React and TypeScript for the frontend?
    
25. What is WXT, and why did you use it to develop your Chrome extension?
    

#### **Backend, APIs and databases**

26. What are Cloudflare Workers? How are they different from traditional backend servers?
    
27. What does serverless architecture mean? What are its advantages and limitations?
    
28. What is Cloudflare D1? How is it different from a traditional relational database such as PostgreSQL?
    
29. How did you design your dictionary API? Explain the request and response flow.
    
30. What are database indexes? How did indexed lookups improve dictionary search performance?
    
31. What is client-side caching? How did you implement caching in your extension?
    
32. What is browser storage? How is it different from local storage in a normal web application?
    
33. How did you implement saved words and user preferences? How would you ensure they persist across browser restarts?
    
34. What would happen if the dictionary API became unavailable? How would you handle failures and improve the user experience?
    

## **Project 3: Distributed Job Scheduler**

### 16 Questions

Node.js · TypeScript · Redis · Lua Scripts · Docker

#### **Project fundamentals and architecture**

35. Explain your Distributed Job Scheduler. What problem does it solve?
    
36. What is a job scheduler? How is it different from a normal task execution system?
    
37. Explain the architecture of your distributed job scheduler. How do producers, Redis queues, and workers interact?
    
38. What is asynchronous job execution? Why is it useful?
    
39. How did you implement delayed and priority-based job scheduling?
    
40. What is a distributed system? Why is your job scheduler considered distributed?
    
41. What happens when multiple workers try to process jobs from the same Redis queue simultaneously?
    

#### **Redis, concurrency and fault tolerance**

42. What is Redis, and why did you use it as a job queue instead of a traditional relational database?
    
43. What are Redis data structures? Which ones are useful for implementing a job queue?
    
44. What are Redis Lua scripts? Why did you use them for atomic job claiming?
    
45. What is a distributed lock? Why is it required in a distributed job scheduler?
    
46. What happens if a worker crashes after claiming a job but before completing it? How does crash recovery work?
    
47. What is exponential backoff? Why is it useful when retrying failed jobs?
    
48. What is a dead-letter queue? When should a job be moved into it?
    
49. How would you prevent the same job from being executed simultaneously by multiple workers?
    
50. What is the difference between at-most-once, at-least-once, and exactly-once processing? Which delivery guarantee would you aim for in your scheduler?