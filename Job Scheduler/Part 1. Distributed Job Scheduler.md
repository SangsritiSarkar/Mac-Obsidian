# Complete Learning Notes

> [!abstract] What this note is about  
> This note explains the Distributed Job Scheduler project from the ground up. Instead of memorising files and commands, we will follow one simple question:
> 
> **When a user asks a backend application to do something time-consuming, how can the application accept the request quickly and complete the work reliably in the background?**
> 
> We will gradually build the answer using HTTP, backend servers, queues, Redis, workers, concurrency, retries, recovery, persistence, and Docker.

---

# Table of Contents

The order below follows the journey of a single job through the system.

1. [The Problem: Why Do We Need a Job Scheduler?](#1-the-problem-why-do-we-need-a-job-scheduler)
    
2. [Understanding the Backend: Client, Server, HTTP](#2-understanding-the-backend-client-server-http)
    
3. [Synchronous vs Asynchronous Processing](#3-synchronous-vs-asynchronous-processing)
    
4. [Introducing the Job Scheduler](#4-introducing-the-job-scheduler)
    
5. [The Architecture: Who Does What?](#5-the-architecture-who-does-what)
    
6. [Redis: Where Jobs Are Stored](#6-redis-where-jobs-are-stored)
    
7. [How Redis Organises Jobs](#7-how-redis-organises-jobs)
    
8. [Following One Job Through the System](#8-following-one-job-through-the-system)
    
9. [Workers and Concurrent Processing](#9-workers-and-concurrent-processing)
    
10. [BLMOVE: Moving Jobs Safely](#10-blmove-moving-jobs-safely)
    
11. [Failures, Retries, and Dead Letter Queues](#11-failures-retries-and-dead-letter-queues)
    
12. [Worker Crashes and Job Recovery](#12-worker-crashes-and-job-recovery)
    
13. [Redis Persistence: Keeping Data Safe](#13-redis-persistence-keeping-data-safe)
    
14. [Docker: Running the Project's Services](#14-docker-running-the-projects-services)
    
15. [Understanding the Repository Structure](#15-understanding-the-repository-structure)
    
16. [Where We Are in the Learning Journey](#16-where-we-are-in-the-learning-journey)
    

---

# 1. The Problem: Why Do We Need a Job Scheduler?

Let's begin with an ordinary application.

Imagine a user registers on a website.

After registration, the application needs to:

- Save the user's details.
    
- Send a welcome email.
    
- Generate a PDF invoice.
    
- Send a notification.
    
- Update some analytics.
    

These operations do not necessarily take the same amount of time.

Saving user information in a database might be quick. Sending an email depends on an external email service and may take longer.

## 1.1 The problem with doing everything together

Imagine the backend performs all these tasks one after another.

<div style="border:1px solid #dc7777;border-radius:14px;padding:16px;margin:12px 0;background:#fff5f5;color:#402525;"> <div style="font-weight:700;font-size:16px;margin-bottom:12px;">❌ Traditional synchronous flow</div> <div style="display:flex;flex-direction:column;align-items:center;gap:7px;"> <div style="background:#ffffff;border:1px solid #d7a0a0;border-radius:9px;padding:10px 16px;width:85%;text-align:center;">👤 User clicks Register</div> <div style="color:#b45353;font-size:20px;">↓</div> <div style="background:#ffffff;border:1px solid #d7a0a0;border-radius:9px;padding:10px 16px;width:85%;text-align:center;">🖥️ Backend receives request</div> <div style="color:#b45353;font-size:20px;">↓</div> <div style="background:#ffffff;border:1px solid #d7a0a0;border-radius:9px;padding:10px 16px;width:85%;text-align:center;">💾 Save user in database</div> <div style="color:#b45353;font-size:20px;">↓</div> <div style="background:#ffffff;border:1px solid #d7a0a0;border-radius:9px;padding:10px 16px;width:85%;text-align:center;">📧 Wait for email service</div> <div style="color:#b45353;font-size:20px;">↓</div> <div style="background:#ffffff;border:1px solid #d7a0a0;border-radius:9px;padding:10px 16px;width:85%;text-align:center;">📄 Generate PDF</div> <div style="color:#b45353;font-size:20px;">↓</div> <div style="background:#ffffff;border:1px solid #d7a0a0;border-radius:9px;padding:10px 16px;width:85%;text-align:center;">🔔 Send notification</div> <div style="color:#b45353;font-size:20px;">↓</div> <div style="background:#fee2e2;border:1px solid #dc7777;border-radius:9px;padding:12px 16px;width:85%;text-align:center;font-weight:700;">HTTP response finally reaches user</div> </div> <p style="font-size:13px;margin:12px 0 0;color:#7f4141;">The user may have to wait for several unrelated operations to finish.</p> </div>

The main problem is that the user's request is waiting for work that does not necessarily need to finish before the user receives a response.

## 1.2 What do we actually want?

We want the application to:

1. Save the user's information.
    
2. Create a background job for the email.
    
3. Put that job somewhere safe.
    
4. Return an HTTP response.
    
5. Let another component send the email later.
    

<div style="border:1px solid #64a98b;border-radius:14px;padding:16px;margin:12px 0;background:#f0fdf6;color:#173e30;"> <div style="font-weight:700;font-size:16px;margin-bottom:12px;">✅ Background-processing approach</div> <div style="display:flex;flex-direction:column;align-items:center;gap:7px;"> <div style="background:white;border:1px solid #8bc5a8;border-radius:9px;padding:10px;width:85%;text-align:center;">👤 User registers</div> <div style="color:#23845b;font-size:20px;">↓</div> <div style="background:white;border:1px solid #8bc5a8;border-radius:9px;padding:10px;width:85%;text-align:center;">🖥️ Backend saves user</div> <div style="color:#23845b;font-size:20px;">↓</div> <div style="background:#dcfce7;border:1px solid #64a98b;border-radius:9px;padding:10px;width:85%;text-align:center;font-weight:700;">📦 Create email job and enqueue it</div> <div style="color:#23845b;font-size:20px;">↓</div> <div style="background:#bbf7d0;border:1px solid #64a98b;border-radius:9px;padding:12px;width:85%;text-align:center;font-weight:700;">⚡ Return HTTP response quickly</div> </div> <div style="border-top:1px dashed #64a98b;margin-top:16px;padding-top:13px;text-align:center;font-size:13px;">Meanwhile, independently:</div> <div style="display:flex;justify-content:center;align-items:center;gap:8px;margin-top:9px;flex-wrap:wrap;"> <div style="background:white;border:1px solid #8bc5a8;border-radius:9px;padding:10px;text-align:center;">📦 Job Queue</div> <div style="font-size:20px;">→</div> <div style="background:white;border:1px solid #8bc5a8;border-radius:9px;padding:10px;text-align:center;">⚙️ Worker</div> <div style="font-size:20px;">→</div> <div style="background:white;border:1px solid #8bc5a8;border-radius:9px;padding:10px;text-align:center;">📧 Email sent</div> </div> </div>

This is the fundamental problem our project solves.

> [!important] Key idea  
> A job scheduler separates accepting a user's request from executing the time-consuming work associated with that request.

---

# 2. Understanding the Backend: Client, Server, HTTP

Before understanding queues, we need to understand the environment in which the queue operates.

## 2.1 What is a client?

A client is something that makes a request to another application or service.

For example:

- A browser.
    
- A mobile application.
    
- Another backend service.
    

When you click a Register button on a website, the browser acts as the client.

## 2.2 What is a backend server?

A backend server is a program that runs somewhere and receives requests from clients.

It contains the application logic.

For example, when you register:

- It receives your registration information.
    
- It validates the information.
    
- It saves the information.
    
- It decides what should happen next.
    

A server is not necessarily a physical computer. In this context, it is the software process that listens for requests and handles them.

## 2.3 What is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is a communication protocol that allows a client and server to exchange messages.

Think of it as a standard format for communication.

There are two important messages:

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:14px 0;"> <div style="border:1px solid #60a5fa;border-radius:12px;padding:13px;background:#eff6ff;color:#1e3a5f;"> <div style="font-size:24px;">📤</div> <b>HTTP Request</b> <p style="font-size:13px;margin-bottom:0;">The client sends a message asking the server to do something.</p> </div> <div style="border:1px solid #4ade80;border-radius:12px;padding:13px;background:#f0fdf4;color:#14532d;"> <div style="font-size:24px;">📥</div> <b>HTTP Response</b> <p style="font-size:13px;margin-bottom:0;">The server sends a message back to the client.</p> </div> </div>

Example:

```
Browser                         Backend
   |                               |
   |------- HTTP Request --------->|
   |                               |
   |        Process request        |
   |                               |
   |<------ HTTP Response ---------|
   |                               |
```

## 2.4 What is an endpoint?

An endpoint is a specific URL path through which a client communicates with a backend.

For example, imagine a backend exposes:

```
POST /register
GET  /jobs
GET  /jobs/123
```

These are illustrative examples, not claims about the exact endpoints in our repository.

A small Express example:

```
app.get("/jobs", (req, res) => {
  res.send("Here are the jobs");
});
```

Let's understand every part:

|Code|Meaning|
|---|---|
|`app`|Express application|
|`.get()`|Handle an HTTP GET request|
|`"/jobs"`|Endpoint path|
|`req`|Incoming request information|
|`res`|Object used to send the response|
|`res.send()`|Sends a response to the client|

## 2.5 What is a database?

A database is an organised collection of data.

A Database Management System (DBMS) is software that manages that data.

Examples:

- PostgreSQL
    
- MySQL
    
- MongoDB
    
- Redis
    

These systems can run as server processes. Applications connect to them to store and retrieve information.

A useful distinction:

<div style="border:1px solid #a78bfa;border-radius:12px;padding:14px;background:#f5f3ff;color:#35245b;margin:12px 0;"> <div style="text-align:center;font-weight:700;margin-bottom:10px;">Application communicates with a DBMS</div> <div style="display:flex;justify-content:center;align-items:center;gap:8px;flex-wrap:wrap;"> <div style="background:white;border:1px solid #a78bfa;padding:12px;border-radius:9px;text-align:center;">🖥️ Backend</div> <div style="font-size:20px;">⇄</div> <div style="background:white;border:1px solid #a78bfa;padding:12px;border-radius:9px;text-align:center;">🗄️ DBMS</div> </div> <p style="text-align:center;font-size:13px;margin-bottom:0;">The DBMS manages the organised data.</p> </div>

In our project, Redis is the central system used to store and organise jobs.

---

# 3. Synchronous vs Asynchronous Processing

Now that we understand HTTP requests and backend servers, let's understand two ways of performing work.

## 3.1 Synchronous processing

Synchronous processing means the current flow waits for an operation to finish before moving to the next step.

Imagine:

```
async function registerUser() {
  await saveUser();
  await sendEmail();
  await generateInvoice();

  return "Registration complete";
}
```

The `await` keyword means the current async function waits for that operation's Promise to settle before continuing.

Visual timeline:

<div style="border:1px solid #d97777;border-radius:12px;padding:14px;margin:12px 0;background:#fff7f7;color:#542626;"> <b>Sequential execution</b> <div style="margin-top:12px;display:grid;grid-template-columns:1fr;gap:7px;"> <div style="background:#fee2e2;border-radius:7px;padding:10px;">1. Save user <span style="float:right;">⏳</span></div> <div style="background:#fecaca;border-radius:7px;padding:10px;">2. Send email <span style="float:right;">⏳</span></div> <div style="background:#fee2e2;border-radius:7px;padding:10px;">3. Generate invoice <span style="float:right;">⏳</span></div> <div style="background:#fca5a5;border-radius:7px;padding:10px;font-weight:700;">4. Return response</div> </div> <p style="font-size:13px;margin-bottom:0;">Each awaited operation must settle before this function continues.</p> </div>

This can be perfectly reasonable when the result is required before responding. But it is inefficient when unrelated work unnecessarily delays the response.

## 3.2 Asynchronous background processing

Instead of executing everything during the HTTP request, the backend creates a job and puts it into a queue.

```
async function registerUser() {
  await saveUser();

  await queue.add({
    type: "WELCOME_EMAIL",
    userId: "123"
  });

  return "Registration accepted";
}
```

The worker can execute the email job independently.

<div style="border:1px solid #60a5fa;border-radius:12px;padding:14px;background:#eff6ff;color:#1e3a5f;margin:12px 0;"> <b>Two separate timelines</b> <div style="margin-top:12px;font-size:13px;font-weight:700;">HTTP REQUEST</div> <div style="display:flex;align-items:center;gap:5px;flex-wrap:wrap;margin-top:7px;"> <div style="background:white;border:1px solid #93c5fd;border-radius:7px;padding:9px;">Save user</div> <div>→</div> <div style="background:white;border:1px solid #93c5fd;border-radius:7px;padding:9px;">Enqueue job</div> <div>→</div> <div style="background:#bfdbfe;border:1px solid #60a5fa;border-radius:7px;padding:9px;font-weight:700;">Respond</div> </div> <div style="border-top:1px dashed #93c5fd;margin:17px 0 12px;"></div> <div style="font-size:13px;font-weight:700;">BACKGROUND EXECUTION</div> <div style="display:flex;align-items:center;gap:5px;flex-wrap:wrap;margin-top:7px;"> <div style="background:white;border:1px solid #93c5fd;border-radius:7px;padding:9px;">Queue</div> <div>→</div> <div style="background:white;border:1px solid #93c5fd;border-radius:7px;padding:9px;">Worker</div> <div>→</div> <div style="background:#bfdbfe;border:1px solid #60a5fa;border-radius:7px;padding:9px;font-weight:700;">Email sent</div> </div> </div>

Notice something important:

**The HTTP response does not necessarily mean the background job has completed.**

It can mean that the application has accepted the request and scheduled the work.

## 3.3 What does asynchronous mean here?

Asynchronous means the application can start work and allow other work to proceed without waiting for that operation to finish.

It does not mean that everything happens simultaneously.

It also does not automatically mean that multiple CPU cores are being used.

This distinction will become important when we discuss workers and concurrency.

---

# 4. Introducing the Job Scheduler

Now we can introduce our project.

A job scheduler is a system that accepts jobs, stores them, decides when they should become eligible for execution, and coordinates workers that execute them.

## 4.1 What exactly is a job?

A job is a unit of work that the system needs to perform.

Examples:

|Job|Work to perform|
|---|---|
|Welcome email|Send an email|
|Generate report|Create a report|
|Process image|Resize an image|
|Send notification|Notify a user|
|Payment reminder|Send a reminder|

A job can be represented as structured data.

For example:

```
{
  "id": "job-123",
  "type": "WELCOME_EMAIL",
  "payload": {
    "userId": "user-456"
  },
  "status": "waiting"
}
```

This is an illustrative job representation.

Let's visualise its parts:

<div style="border:1px solid #8b9cf6;border-radius:12px;padding:14px;background:#f5f6ff;color:#29335f;margin:12px 0;"> <div style="font-weight:700;margin-bottom:10px;">Anatomy of a job</div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;margin-bottom:7px;"> <b style="color:#4f46e5;">id</b> <div style="font-size:13px;">Identifies this particular job.</div> <code>job-123</code> </div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;margin-bottom:7px;"> <b style="color:#4f46e5;">type</b> <div style="font-size:13px;">Tells the system what kind of work to perform.</div> <code>WELCOME_EMAIL</code> </div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;margin-bottom:7px;"> <b style="color:#4f46e5;">payload</b> <div style="font-size:13px;">Contains the information required to perform the work.</div> <code>userId: user-456</code> </div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;"> <b style="color:#4f46e5;">status</b> <div style="font-size:13px;">Describes the current state of the job.</div> <code>waiting</code> </div> </div>

## 4.2 Why do we need a queue?

Imagine 100 users submit 100 jobs.

We don't necessarily want the backend to execute all 100 jobs immediately.

Instead, we need somewhere to store them until workers are ready.

That place is the queue.

A queue is a data structure or system used to hold work until it can be processed.

Think of a restaurant:

- Customers place orders.
    
- Orders wait in the kitchen queue.
    
- Chefs pick up orders.
    
- Chefs prepare them.
    
- Completed orders leave the queue.
    

The job scheduler works similarly.

<div style="border:1px solid #d6a64e;border-radius:14px;padding:15px;background:#fffbeb;color:#573b12;margin:12px 0;"> <div style="font-weight:700;text-align:center;">🍽️ Restaurant analogy</div> <div style="display:flex;justify-content:space-around;gap:8px;flex-wrap:wrap;margin:15px 0;"> <div style="text-align:center;flex:1;min-width:75px;"><div style="font-size:30px;">🧑</div><b>Customer</b><div style="font-size:12px;">Submits order</div></div> <div style="text-align:center;flex:1;min-width:75px;"><div style="font-size:30px;">🧾</div><b>Order queue</b><div style="font-size:12px;">Stores orders</div></div> <div style="text-align:center;flex:1;min-width:75px;"><div style="font-size:30px;">👨‍🍳</div><b>Chef</b><div style="font-size:12px;">Processes order</div></div> <div style="text-align:center;flex:1;min-width:75px;"><div style="font-size:30px;">🍲</div><b>Completed</b><div style="font-size:12px;">Order ready</div></div> </div> <div style="text-align:center;font-size:13px;">In our project: Customer → Producer → Redis queue → Worker → Job handler</div> </div>

---

# 5. The Architecture: Who Does What?

Now let's understand the major components.

## 5.1 Producer

The producer creates or submits a job.

For example, when a user registers, the backend may create a welcome-email job.

The producer does not need to send the email itself. Its responsibility is to submit the work.

## 5.2 Queue

The queue stores jobs until they are ready to be processed.

In this project, Redis provides the data structures used to store and organise jobs.

## 5.3 Worker

A worker is a component that retrieves jobs from the queue and executes them.

For example, a worker might retrieve a welcome-email job and invoke the email handler.

## 5.4 Job handler

A job handler contains the actual business logic for a job.

For example:

```
async function sendWelcomeEmail(payload) {
  // Use the payload to identify the user.
  // Call the email service.
  // Complete the email operation.
}
```

This is illustrative code, not an exact extract from the repository.

## 5.5 Redis

Redis stores the job data and queue information.

It is an in-memory data structure store that runs as a server.

Our application connects to Redis through a Redis client library.

## 5.6 Putting the components together

<div style="border:1px solid #8b9cf6;border-radius:16px;padding:16px;background:#f8f9ff;color:#27315b;margin:14px 0;"> <div style="text-align:center;font-weight:700;font-size:17px;margin-bottom:15px;">Job Scheduler — High-level architecture</div> <div style="display:flex;justify-content:center;"> <div style="width:85%;text-align:center;background:white;border:1px solid #a5b4fc;border-radius:10px;padding:12px;"> <div style="font-size:25px;">👤</div> <b>Client / User</b> <div style="font-size:12px;">Requests work</div> </div> </div> <div style="text-align:center;font-size:20px;padding:5px;">↓</div> <div style="width:85%;margin:auto;text-align:center;background:#e0e7ff;border:1px solid #818cf8;border-radius:10px;padding:12px;"> <div style="font-size:25px;">🖥️</div> <b>Backend / Producer</b> <div style="font-size:12px;">Creates and submits jobs</div> </div> <div style="text-align:center;font-size:20px;padding:5px;">↓</div> <div style="border:2px solid #8b9cf6;border-radius:12px;padding:12px;background:#eef2ff;"> <div style="text-align:center;font-weight:700;">🗄️ REDIS</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:10px;text-align:center;font-size:12px;"> <div style="background:white;border:1px solid #a5b4fc;padding:10px;border-radius:7px;">Active queue</div> <div style="background:white;border:1px solid #a5b4fc;padding:10px;border-radius:7px;">Delayed queue</div> <div style="background:white;border:1px solid #a5b4fc;padding:10px;border-radius:7px;">Processing queue</div> <div style="background:white;border:1px solid #a5b4fc;padding:10px;border-radius:7px;">Dead Letter Queue</div> </div> </div> <div style="text-align:center;font-size:20px;padding:5px;">↓</div> <div style="display:flex;justify-content:center;gap:8px;flex-wrap:wrap;"> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:9px;padding:12px;text-align:center;flex:1;min-width:110px;"> <div style="font-size:24px;">⚙️</div><b>Worker 1</b> </div> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:9px;padding:12px;text-align:center;flex:1;min-width:110px;"> <div style="font-size:24px;">⚙️</div><b>Worker 2</b> </div> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:9px;padding:12px;text-align:center;flex:1;min-width:110px;"> <div style="font-size:24px;">⚙️</div><b>Worker 3</b> </div> </div> <div style="text-align:center;font-size:20px;padding:5px;">↓</div> <div style="background:#d1fae5;border:1px solid #6dbb91;border-radius:10px;padding:12px;text-align:center;"> <div style="font-size:25px;">✅</div> <b>Job handlers execute the actual work</b> </div> </div>

The important distinction:

|Component|Responsibility|
|---|---|
|Producer|Creates and submits jobs|
|Redis|Stores and organises jobs|
|Worker|Retrieves and executes jobs|
|Handler|Contains the actual job logic|

---

# 6. Redis: Where Jobs Are Stored

We now know that Redis stores our jobs. Let's understand what Redis actually is.

## 6.1 Is Redis a database or a server?

Redis is an in-memory data structure store.

It runs as a server process and accepts commands from connected clients.

An application does not directly manipulate Redis's internal memory. It sends commands through a Redis client.

<div style="border:1px solid #60a5fa;border-radius:12px;padding:15px;background:#eff6ff;color:#1e3a5f;margin:12px 0;"> <div style="text-align:center;font-weight:700;margin-bottom:12px;">How the application talks to Redis</div> <div style="display:flex;align-items:center;justify-content:center;gap:7px;flex-wrap:wrap;"> <div style="background:white;border:1px solid #93c5fd;border-radius:9px;padding:12px;text-align:center;"> <div style="font-size:25px;">💻</div><b>Node.js app</b> </div> <div style="text-align:center;"> <div style="font-size:20px;">⇄</div> <div style="font-size:11px;">Commands</div> </div> <div style="background:white;border:1px solid #93c5fd;border-radius:9px;padding:12px;text-align:center;"> <div style="font-size:25px;">🔌</div><b>Redis client</b> </div> <div style="text-align:center;"> <div style="font-size:20px;">⇄</div> <div style="font-size:11px;">Connection</div> </div> <div style="background:#bfdbfe;border:1px solid #60a5fa;border-radius:9px;padding:12px;text-align:center;"> <div style="font-size:25px;">🗄️</div><b>Redis server</b> </div> </div> </div>

In our project, the Redis client library is `ioredis`.

It allows TypeScript/JavaScript code to communicate with Redis.

## 6.2 What does in-memory mean?

RAM is the computer's working memory.

It is fast, but ordinary RAM contents are not guaranteed to survive a machine restart.

Redis keeps its active dataset in memory, which makes many operations very fast.

However, Redis can also use persistence mechanisms to save data to disk. We will cover those later.

## 6.3 What is a Redis key?

Redis stores data under keys.

A key is a name used to identify a piece of data.

For example:

```
scheduler:active
scheduler:delayed
scheduler:processing
scheduler:dlq
```

These names identify the different structures used by our scheduler.

The `scheduler` prefix is a namespace. It helps group related keys together.

Think of the keys as labels on storage containers.

<div style="border:1px solid #c4a1e8;border-radius:12px;padding:14px;background:#faf5ff;color:#45245e;margin:12px 0;"> <div style="text-align:center;font-weight:700;margin-bottom:10px;">Redis key organisation</div> <div style="background:white;border:1px solid #c4a1e8;border-radius:8px;padding:10px;margin-bottom:7px;"><b>scheduler:active</b><div style="font-size:12px;">Jobs ready to be picked up</div></div> <div style="background:white;border:1px solid #c4a1e8;border-radius:8px;padding:10px;margin-bottom:7px;"><b>scheduler:delayed</b><div style="font-size:12px;">Jobs waiting for their scheduled time</div></div> <div style="background:white;border:1px solid #c4a1e8;border-radius:8px;padding:10px;margin-bottom:7px;"><b>scheduler:processing</b><div style="font-size:12px;">Jobs currently claimed by workers</div></div> <div style="background:white;border:1px solid #c4a1e8;border-radius:8px;padding:10px;"><b>scheduler:dlq</b><div style="font-size:12px;">Jobs that have exhausted their retry attempts or been moved to the failure queue</div></div> </div>

---

# 7. How Redis Organises Jobs

Redis supports different data structures.

A data structure is simply a way of organising information so that particular operations can be performed efficiently.

Our scheduler uses Redis LISTs and a SORTED SET (ZSET).

## 7.1 Redis LIST

A Redis LIST is an ordered collection of elements.

Imagine a line of job tickets.

```
LEFT                         RIGHT
  ↓                             ↓
[J1]  [J2]  [J3]  [J4]  [J5]
```

Redis provides operations such as:

|Command|Meaning|
|---|---|
|`LPUSH`|Insert at the left|
|`RPUSH`|Insert at the right|
|`LPOP`|Remove from the left|
|`RPOP`|Remove from the right|

Example:

```
LPUSH scheduler:active job-1
LPUSH scheduler:active job-2
```

The list becomes:

```
LEFT
  ↓
[job-2] → [job-1]
              ↑
             RIGHT
```

The newest inserted item is on the left in this example.

The exact order depends on which push and pop operations the application uses.

## 7.2 Redis SORTED SET (ZSET)

A sorted set stores unique members along with numerical scores.

Redis automatically orders members by their scores.

This is useful when jobs should become eligible at particular times.

Imagine three jobs:

|Job|Scheduled time|
|---|---|
|Job A|10:05|
|Job B|10:02|
|Job C|10:08|

The sorted set orders them by score:

<div style="border:1px solid #d6a64e;border-radius:12px;padding:14px;background:#fffbeb;color:#573b12;margin:12px 0;"> <b>Delayed queue — sorted by scheduled timestamp</b> <div style="display:flex;flex-direction:column;gap:7px;margin-top:12px;"> <div style="display:flex;justify-content:space-between;background:white;border:1px solid #e5c77e;border-radius:7px;padding:10px;"><b>Job B</b><span>10:02</span></div> <div style="display:flex;justify-content:space-between;background:white;border:1px solid #e5c77e;border-radius:7px;padding:10px;"><b>Job A</b><span>10:05</span></div> <div style="display:flex;justify-content:space-between;background:white;border:1px solid #e5c77e;border-radius:7px;padding:10px;"><b>Job C</b><span>10:08</span></div> </div> <p style="font-size:12px;margin-bottom:0;">The score represents a numerical timestamp. The display above uses readable clock times.</p> </div>

A sorted set is particularly useful for delayed jobs because the scheduler can inspect the earliest scheduled jobs first.

## 7.3 Why not use one list for everything?

Because different jobs have different requirements.

- Ready jobs need to be picked up.
    
- Delayed jobs must wait until a particular time.
    
- Processing jobs have already been claimed by workers.
    
- Failed jobs may need to be retained separately.
    

Different Redis data structures make these responsibilities easier to manage.

## 7.4 The four important queue locations

<div style="border:1px solid #a78bfa;border-radius:14px;padding:15px;background:#faf5ff;color:#3f2a59;margin:12px 0;"> <div style="text-align:center;font-weight:700;font-size:16px;margin-bottom:12px;">The four main Redis queue locations</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;"> <div style="background:white;border:1px solid #a78bfa;border-radius:9px;padding:12px;"> <div style="font-size:23px;">📥</div><b>ACTIVE</b><div style="font-size:12px;">Ready for workers</div><code style="font-size:11px;">scheduler:active</code> <div style="font-size:11px;margin-top:5px;color:#6d28d9;">LIST</div> </div> <div style="background:white;border:1px solid #a78bfa;border-radius:9px;padding:12px;"> <div style="font-size:23px;">⏰</div><b>DELAYED</b><div style="font-size:12px;">Waiting for due time</div><code style="font-size:11px;">scheduler:delayed</code> <div style="font-size:11px;margin-top:5px;color:#6d28d9;">ZSET</div> </div> <div style="background:white;border:1px solid #a78bfa;border-radius:9px;padding:12px;"> <div style="font-size:23px;">⚙️</div><b>PROCESSING</b><div style="font-size:12px;">Claimed by a worker</div><code style="font-size:11px;">scheduler:processing</code> <div style="font-size:11px;margin-top:5px;color:#6d28d9;">LIST</div> </div> <div style="background:white;border:1px solid #a78bfa;border-radius:9px;padding:12px;"> <div style="font-size:23px;">📦</div><b>DLQ</b><div style="font-size:12px;">Failed jobs retained separately</div><code style="font-size:11px;">scheduler:dlq</code> <div style="font-size:11px;margin-top:5px;color:#6d28d9;">LIST</div> </div> </div> </div>

These are not four separate Redis servers. They are different Redis data structures identified by different keys.

---

# 8. Following One Job Through the System

Now let's connect everything.

Imagine the backend receives a request to schedule a report-generation job.

We will follow that same job through the scheduler.

## 8.1 Step 1 — The producer creates the job

The producer creates a job object.

```
const job = {
  id: "job-101",
  type: "GENERATE_REPORT",
  payload: {
    reportId: "report-55"
  }
};
```

The job contains:

- An identifier.
    
- A type.
    
- A payload.
    

The producer submits it to the queue.

## 8.2 Step 2 — The queue stores the job

If the job is ready immediately, it can be placed into the active queue.

```
scheduler:active

LEFT
 ↓
[job-101]
```

If the job is scheduled for a future time, it belongs in the delayed sorted set instead.

## 8.3 Step 3 — Delayed jobs become active

The project contains delayed-job promotion logic in `queue.ts`.

A promoter checks whether delayed jobs have reached their scheduled time.

For example:

```
Current time: 10:00

Job A scheduled for: 10:05
Job B scheduled for: 10:10
```

At 10:00, neither job is ready.

At 10:05, Job A becomes eligible to move into the active queue.

<div style="border:1px solid #d6a64e;border-radius:13px;padding:14px;background:#fffbeb;color:#573b12;margin:12px 0;"> <b>Delayed job promotion — visual timeline</b> <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:7px;margin-top:12px;"> <div style="background:white;border:1px solid #e5c77e;border-radius:8px;padding:10px;text-align:center;"> <b>10:00</b><div style="font-size:23px;margin:6px;">⏳</div><div style="font-size:12px;">Job A waits in delayed queue</div> </div> <div style="background:white;border:1px solid #e5c77e;border-radius:8px;padding:10px;text-align:center;"> <b>10:05</b><div style="font-size:23px;margin:6px;">🔔</div><div style="font-size:12px;">Job A becomes due</div> </div> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:8px;padding:10px;text-align:center;"> <b>10:05+</b><div style="font-size:23px;margin:6px;">📥</div><div style="font-size:12px;">Job A moves to active</div> </div> </div> </div>

The project uses a recurring timer (`setInterval`) to run promotion checks.

A timer does not mean that Redis automatically knows when a job is due. The application periodically checks and promotes eligible jobs.

## 8.4 Step 4 — A worker picks up the job

A worker waits for jobs in the active queue.

When a job is available, the worker retrieves it and moves it into the processing queue.

Why do we need a processing queue?

Because we need to distinguish between:

- Jobs waiting to be processed.
    
- Jobs already claimed by a worker.
    

This distinction becomes extremely important if a worker crashes.

We will understand the exact mechanism in the BLMOVE section.

## 8.5 Step 5 — The worker executes the job

The worker identifies the job type and invokes the appropriate handler.

For example:

```
GENERATE_REPORT
       |
       v
Report generation handler
       |
       v
Generate report
```

The handler performs the actual work.

## 8.6 Step 6 — Success or failure

If the handler succeeds, the job can be removed from the processing queue.

If it fails, the retry logic determines what should happen next.

The complete journey:

<div style="border:1px solid #8b9cf6;border-radius:15px;padding:15px;background:#f8f9ff;color:#27315b;margin:14px 0;"> <div style="font-weight:700;text-align:center;font-size:16px;margin-bottom:13px;">One job's complete journey</div> <div style="display:flex;flex-direction:column;align-items:center;gap:5px;"> <div style="background:white;border:1px solid #a5b4fc;border-radius:9px;padding:10px;width:90%;text-align:center;"><b>1. Producer</b><div style="font-size:12px;">Creates job</div></div> <div>↓</div> <div style="background:#ede9fe;border:1px solid #a78bfa;border-radius:9px;padding:10px;width:90%;text-align:center;"><b>2. Delayed or Active</b><div style="font-size:12px;">Job waits until eligible</div></div> <div>↓</div> <div style="background:#dbeafe;border:1px solid #60a5fa;border-radius:9px;padding:10px;width:90%;text-align:center;"><b>3. Processing</b><div style="font-size:12px;">Worker claims job</div></div> <div>↓</div> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:9px;padding:10px;width:90%;text-align:center;"><b>4. Handler</b><div style="font-size:12px;">Executes the work</div></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;width:90%;margin-top:5px;"> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:9px;padding:11px;text-align:center;"><b>✅ Success</b><div style="font-size:12px;">Job completes</div></div> <div style="background:#fee2e2;border:1px solid #e99a9a;border-radius:9px;padding:11px;text-align:center;"><b>❌ Failure</b><div style="font-size:12px;">Retry or DLQ</div></div> </div> </div> </div>

---

# 9. Workers and Concurrent Processing

We have mentioned workers several times. Now let's understand them properly.

## 9.1 What is a worker?

A worker is a program component responsible for executing background jobs.

It generally performs these steps:

1. Wait for a job.
    
2. Retrieve the job.
    
3. Execute the correct handler.
    
4. Handle success or failure.
    
5. Continue looking for more work.
    

## 9.2 What is concurrency?

Concurrency means multiple tasks can make progress during overlapping periods.

Imagine three jobs:

- Job A sends an email.
    
- Job B generates a report.
    
- Job C processes an image.
    

With multiple workers, different jobs can be processed at overlapping times.

<div style="border:1px solid #60a5fa;border-radius:12px;padding:14px;background:#eff6ff;color:#1e3a5f;margin:12px 0;"> <b>One worker</b> <div style="display:grid;grid-template-columns:1fr;gap:6px;margin:10px 0;"> <div style="background:white;border:1px solid #93c5fd;padding:9px;border-radius:7px;">Worker → Job A</div> <div style="background:white;border:1px solid #93c5fd;padding:9px;border-radius:7px;">Then → Job B</div> <div style="background:white;border:1px solid #93c5fd;padding:9px;border-radius:7px;">Then → Job C</div> </div> <div style="border-top:1px dashed #93c5fd;margin:13px 0;"></div> <b>Multiple workers</b> <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px;margin:10px 0;text-align:center;font-size:12px;"> <div style="background:#dbeafe;border:1px solid #93c5fd;padding:10px;border-radius:7px;"><b>Worker 1</b><div>Job A</div></div> <div style="background:#dbeafe;border:1px solid #93c5fd;padding:10px;border-radius:7px;"><b>Worker 2</b><div>Job B</div></div> <div style="background:#dbeafe;border:1px solid #93c5fd;padding:10px;border-radius:7px;"><b>Worker 3</b><div>Job C</div></div> </div> <p style="font-size:12px;margin-bottom:0;">Different jobs can progress independently.</p> </div>

## 9.3 What is worker concurrency?

Worker concurrency is the number of jobs a worker is allowed to process at the same time.

Our project has a configuration value:

```
WORKER_CONCURRENCY=5
```

This means the worker is configured for a concurrency limit of five.

It does not mean that five physical CPU cores are automatically being used.

Node.js uses an event loop, and asynchronous I/O operations can overlap without blocking the entire application.

## 9.4 Concurrency is not the same as parallelism

|Concurrency|Parallelism|
|---|---|
|Multiple tasks make progress during overlapping periods|Multiple tasks literally execute at the same instant|
|Can happen through asynchronous I/O|Usually involves multiple execution resources|
|Does not require multiple CPU cores|Often uses multiple CPU cores|

This distinction is important when discussing Node.js architecture.

---

# 10. BLMOVE: Moving Jobs Safely

This is one of the most important parts of the project.

We need to understand why the scheduler has both an active queue and a processing queue.

## 10.1 The dangerous approach: simply removing a job

Imagine the active queue contains:

```
[job-101]
```

A worker removes the job from the active queue.

Then the worker crashes before completing the job.

What happens?

The job has disappeared from the active queue, but it has not completed.

<div style="border:1px solid #dc7777;border-radius:12px;padding:14px;background:#fff5f5;color:#542626;margin:12px 0;"> <b>❌ Problem with removing before processing</b> <div style="display:flex;align-items:center;gap:8px;margin:12px 0;"> <div style="background:white;border:1px solid #d7a0a0;border-radius:8px;padding:10px;flex:1;text-align:center;">Active queue<br/><b>job-101</b></div> <div>→</div> <div style="background:white;border:1px solid #d7a0a0;border-radius:8px;padding:10px;flex:1;text-align:center;">Worker<br/><b>pops job</b></div> </div> <div style="text-align:center;font-size:22px;">↓</div> <div style="background:#fee2e2;border:1px solid #dc7777;border-radius:8px;padding:12px;text-align:center;font-weight:700;">💥 Worker crashes</div> <div style="text-align:center;font-size:22px;">↓</div> <div style="background:#fecaca;border:1px solid #dc7777;border-radius:8px;padding:12px;text-align:center;font-weight:700;">Job is no longer in the active queue!</div> </div>

This creates a job-loss problem.

## 10.2 The safer approach: active → processing

Instead of removing the job and keeping it only in the worker's memory, the scheduler moves it into a processing queue.

Now the job is still represented in Redis while the worker is handling it.

```
ACTIVE QUEUE                 PROCESSING QUEUE
[job-101]        ------->    [job-101]
```

The worker has claimed the job, but the system still has a record of it.

## 10.3 What is BLMOVE?

`BLMOVE` is a Redis command that:

- Moves an element from one LIST to another LIST.
    
- Can wait if the source list is empty.
    
- Performs the move atomically.
    

The command has this general form:

```
BLMOVE source destination source-side destination-side timeout
```

Our project uses this code in `src/worker.ts`:

```
rawJob = await this.blockingRedis.blmove(
  QUEUE_ACTIVE,
  QUEUE_PROCESSING,
  "LEFT",
  "LEFT",
  this.blockTimeoutSec,
);
```

Let's understand every argument.

|Argument|Meaning|
|---|---|
|`QUEUE_ACTIVE`|Source list|
|`QUEUE_PROCESSING`|Destination list|
|`"LEFT"`|Remove from the left of the source|
|`"LEFT"`|Insert at the left of the destination|
|`this.blockTimeoutSec`|Maximum time to wait if source is empty|

## 10.4 Visualising the actual movement

Before BLMOVE:

<div style="border:1px solid #93a4e8;border-radius:12px;padding:13px;background:#f5f7ff;color:#27315b;margin:10px 0;"> <b>Before</b> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:10px;"> <div style="background:white;border:1px solid #93a4e8;border-radius:8px;padding:10px;text-align:center;"><b>ACTIVE</b><div style="margin-top:7px;background:#dbeafe;padding:8px;border-radius:6px;">job-101</div></div> <div style="background:white;border:1px solid #93a4e8;border-radius:8px;padding:10px;text-align:center;"><b>PROCESSING</b><div style="margin-top:7px;color:#64748b;padding:8px;">Empty</div></div> </div> </div>

After BLMOVE:

<div style="border:1px solid #64a98b;border-radius:12px;padding:13px;background:#f0fdf6;color:#173e30;margin:10px 0;"> <b>After</b> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:10px;"> <div style="background:white;border:1px solid #8bc5a8;border-radius:8px;padding:10px;text-align:center;"><b>ACTIVE</b><div style="margin-top:7px;color:#64748b;padding:8px;">Empty</div></div> <div style="background:white;border:1px solid #8bc5a8;border-radius:8px;padding:10px;text-align:center;"><b>PROCESSING</b><div style="margin-top:7px;background:#bbf7d0;padding:8px;border-radius:6px;">job-101</div></div> </div> </div>

The important point is that the move is one atomic Redis operation.

## 10.5 What does atomic mean?

Atomic means an operation is performed as one indivisible unit from the perspective of other Redis clients.

For BLMOVE, another client cannot observe the job in an intermediate state where it has already been removed from the source but has not yet been inserted into the destination.

Think of transferring money between two accounts:

```
Account A: -₹100
Account B: +₹100
```

You don't want another operation to observe an inconsistent halfway state.

Similarly, we don't want another worker to observe a job disappearing from one queue without appearing in the other.

## 10.6 Why does BLMOVE have a B?

The `B` means blocking.

If the source queue is empty, Redis can wait for an element to become available, up to the specified timeout.

Without blocking, a worker might repeatedly ask:

```
Are there jobs?
Are there jobs?
Are there jobs?
Are there jobs?
```

This is called polling.

A blocking operation allows Redis to wait rather than requiring the worker to repeatedly issue commands.

## 10.7 What does await do here?

In the code:

```
rawJob = await this.blockingRedis.blmove(...);
```

`await` pauses the current asynchronous function until the Promise settles.

It does not freeze the entire Node.js application.

Other asynchronous work can continue while this function is waiting.

---

# 11. Failures, Retries, and Dead Letter Queues

Real systems fail.

A worker might call an external API, but that API may temporarily be unavailable.

For example:

- The email service is temporarily down.
    
- A network request times out.
    
- A third-party service returns an error.
    
- A required resource is temporarily unavailable.
    

The scheduler needs a failure-handling strategy.

## 11.1 Why not simply discard failed jobs?

Imagine a report-generation job fails because a temporary service is unavailable.

If the scheduler immediately discards it, the user may never receive the report.

Instead, the scheduler can try again.

This is called retrying.

## 11.2 Retry attempts

Imagine a job is allowed three attempts.

```
Attempt 1 → Failed
Attempt 2 → Failed
Attempt 3 → Failed
```

After the allowed attempts are exhausted, the job may be moved to the Dead Letter Queue.

## 11.3 What is a Dead Letter Queue?

A Dead Letter Queue (DLQ) is a separate queue used to retain jobs that could not be successfully processed under the configured retry policy.

It helps keep failed jobs separate from ordinary work.

<div style="border:1px solid #dc7777;border-radius:13px;padding:14px;background:#fff5f5;color:#542626;margin:12px 0;"> <b>Retry and DLQ flow</b> <div style="display:flex;flex-direction:column;align-items:center;gap:6px;margin-top:12px;"> <div style="background:white;border:1px solid #d7a0a0;border-radius:8px;padding:10px;width:80%;text-align:center;">⚙️ Worker processes job</div> <div>↓</div> <div style="background:#fee2e2;border:1px solid #d7a0a0;border-radius:8px;padding:10px;width:80%;text-align:center;">❌ Job fails</div> <div>↓</div> <div style="background:white;border:1px solid #d7a0a0;border-radius:8px;padding:10px;width:80%;text-align:center;">Are retries remaining?</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;width:100%;margin-top:5px;"> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:8px;padding:10px;text-align:center;"><b>YES</b><div style="font-size:12px;">Schedule another attempt</div></div> <div style="background:#fecaca;border:1px solid #dc7777;border-radius:8px;padding:10px;text-align:center;"><b>NO</b><div style="font-size:12px;">Move to DLQ</div></div> </div> </div> </div>

## 11.4 What is backoff?

Backoff is a strategy that waits before retrying a failed operation.

Instead of retrying immediately, the system waits for some time.

For example:

|Attempt|Example wait|
|---|---|
|1|1 second|
|2|2 seconds|
|3|4 seconds|
|4|8 seconds|

This is an example of exponential backoff.

It prevents a struggling external service from receiving a large number of immediate repeated requests.

The project contains retry logic in `retry.ts`, including `calcBackoff()` and `handleFailure()`.

The configured defaults include:

```
RETRY_BASE_DELAY_MS=1000
RETRY_MAX_DELAY_MS=30000
```

These values represent the base delay and maximum delay used by the retry configuration.

---

# 12. Worker Crashes and Job Recovery

We now understand why a job is moved into the processing queue.

But another question remains:

**What happens if the worker crashes while the job is in the processing queue?**

## 12.1 The crash scenario

Imagine:

1. Job A is in the active queue.
    
2. Worker 1 claims Job A.
    
3. BLMOVE moves Job A into the processing queue.
    
4. Worker 1 crashes before finishing the job.
    

The job is no longer in the active queue.

But it is still present in the processing queue.

<div style="border:1px solid #dc7777;border-radius:12px;padding:14px;background:#fff5f5;color:#542626;margin:12px 0;"> <b>Worker crash scenario</b> <div style="display:flex;align-items:center;gap:7px;margin:12px 0;"> <div style="background:white;border:1px solid #d7a0a0;border-radius:8px;padding:10px;flex:1;text-align:center;">Active<br/><b>Job A</b></div> <div>→</div> <div style="background:white;border:1px solid #d7a0a0;border-radius:8px;padding:10px;flex:1;text-align:center;">Processing<br/><b>Job A</b></div> </div> <div style="text-align:center;font-size:24px;">↓</div> <div style="background:#fecaca;border:1px solid #dc7777;border-radius:8px;padding:12px;text-align:center;font-weight:700;">💥 Worker crashes</div> <div style="text-align:center;font-size:24px;">↓</div> <div style="background:white;border:1px solid #d7a0a0;border-radius:8px;padding:12px;text-align:center;">Job A remains in processing</div> </div>

## 12.2 How does the scheduler recover?

The project contains a method called:

```
Queue.rescueStuckJobs()
```

This method is part of the recovery logic.

At startup, the queue can inspect the processing queue and move orphaned jobs back into the active queue.

An orphaned job is a job that remains in processing even though the worker that claimed it is no longer handling it.

Visual recovery:

<div style="border:1px solid #64a98b;border-radius:12px;padding:14px;background:#f0fdf6;color:#173e30;margin:12px 0;"> <b>Recovery after restart</b> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin:12px 0;"> <div style="background:white;border:1px solid #8bc5a8;border-radius:8px;padding:11px;text-align:center;"><b>Processing</b><div style="background:#bbf7d0;padding:8px;border-radius:6px;margin-top:7px;">Job A</div></div> <div style="background:white;border:1px solid #8bc5a8;border-radius:8px;padding:11px;text-align:center;"><b>Active</b><div style="color:#64748b;padding:8px;margin-top:7px;">Empty</div></div> </div> <div style="text-align:center;font-size:22px;">↓</div> <div style="background:#dcfce7;border:1px solid #64a98b;border-radius:8px;padding:11px;text-align:center;font-weight:700;">Queue.rescueStuckJobs()</div> <div style="text-align:center;font-size:22px;">↓</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:5px;"> <div style="background:white;border:1px solid #8bc5a8;border-radius:8px;padding:11px;text-align:center;"><b>Processing</b><div style="color:#64748b;padding:8px;margin-top:7px;">Empty</div></div> <div style="background:white;border:1px solid #8bc5a8;border-radius:8px;padding:11px;text-align:center;"><b>Active</b><div style="background:#bbf7d0;padding:8px;border-radius:6px;margin-top:7px;">Job A</div></div> </div> <p style="font-size:12px;margin-bottom:0;">The recovered job can be picked up again by a worker.</p> </div>

## 12.3 At-least-once delivery

Now consider a slightly different situation.

A worker successfully completes the actual work but crashes before the system records that the job has completed.

The job may be recovered and executed again.

This means the same job can potentially run more than once.

This is called at-least-once delivery.

It means the system aims to ensure that a job is not silently lost, but duplicate execution is possible.

## 12.4 What is idempotency?

Idempotency means repeating an operation produces the same intended final result as performing it once.

For example:

```
Set order status = CONFIRMED
```

Repeating this operation leaves the order confirmed.

But consider:

```
Increase account balance by ₹100
```

Repeating that operation twice adds ₹200.

That operation is not naturally idempotent.

For systems that may retry jobs, idempotency is important because the same work may be executed again.

> [!important] Key takeaway  
> Moving jobs safely and recovering them helps prevent job loss. But recovery can lead to duplicate execution, so job handlers should be designed carefully.

---

# 13. Redis Persistence: Keeping Data Safe

So far, Redis has been storing our jobs in memory.

But what happens if Redis shuts down?

Would all the data disappear?

Redis supports persistence mechanisms that save data to disk.

## 13.1 RAM vs disk

Think of RAM as a desk where you are currently working.

Think of disk storage as a filing cabinet where you keep records for later.

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0;"> <div style="border:1px solid #60a5fa;border-radius:12px;padding:13px;background:#eff6ff;color:#1e3a5f;"> <div style="font-size:27px;">⚡</div><b>RAM</b> <ul style="font-size:12px;padding-left:17px;"><li>Fast working memory</li><li>Redis keeps its active dataset here</li><li>Volatile by itself</li></ul> </div> <div style="border:1px solid #d6a64e;border-radius:12px;padding:13px;background:#fffbeb;color:#573b12;"> <div style="font-size:27px;">💽</div><b>Disk</b> <ul style="font-size:12px;padding-left:17px;"><li>Persistent storage</li><li>Can retain saved data after restart</li><li>Generally slower than RAM</li></ul> </div> </div>

Redis can save its dataset using two important persistence approaches.

## 13.2 RDB — snapshots

RDB creates snapshots of the Redis dataset at particular points in time.

Imagine taking a photograph of the current state.

```
10:00       10:01       10:02       10:03
  |           |           |           |
Snapshot    Writes      Writes     Snapshot
```

If Redis restarts, it can load a saved snapshot.

However, writes made after the latest snapshot may not be present in that snapshot.

## 13.3 AOF — Append Only File

AOF records write operations so Redis can reconstruct its dataset by replaying them during recovery.

Imagine a notebook where every change is recorded.

```
1. Add job-101
2. Add job-102
3. Move job-101
4. Remove completed job
```

Redis can replay the recorded operations to reconstruct the data.

<div style="border:1px solid #8b9cf6;border-radius:12px;padding:14px;background:#f5f6ff;color:#27315b;margin:12px 0;"> <b>How AOF helps restore Redis</b> <div style="display:flex;flex-direction:column;align-items:center;gap:7px;margin-top:12px;"> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;width:90%;text-align:center;">✍️ Redis write operations happen</div> <div>↓</div> <div style="background:#e0e7ff;border:1px solid #8b9cf6;border-radius:8px;padding:10px;width:90%;text-align:center;">📝 AOF records write operations</div> <div>↓</div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;width:90%;text-align:center;">💥 Redis restarts</div> <div>↓</div> <div style="background:#e0e7ff;border:1px solid #8b9cf6;border-radius:8px;padding:10px;width:90%;text-align:center;">📖 Redis replays AOF data</div> <div>↓</div> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:8px;padding:10px;width:90%;text-align:center;font-weight:700;">✅ Dataset reconstructed</div> </div> </div>

Important distinction:

**The AOF is not the live Redis dataset.**

The live dataset is maintained in memory. AOF is a persistent record that helps Redis rebuild that dataset.

## 13.4 What is fsync?

`fsync` is an operating-system operation that asks the system to synchronise pending file changes to the underlying storage.

Redis provides different AOF synchronisation policies.

|Setting|Meaning|
|---|---|
|`appendfsync always`|Request a sync after every write|
|`appendfsync everysec`|Request sync approximately once per second|
|`appendfsync no`|Let the operating system decide when to sync|

The `everysec` setting does not mean Redis waits one second and then appends exactly one combined operation.

Multiple writes may be recorded, and a synchronisation request may flush the accumulated data.

## 13.5 Redis 7 AOF files

Redis 7 can use a multipart AOF format.

Depending on configuration and state, you may see files such as:

```
/data/
  appendonlydir/
    appendonly.aof.manifest
    appendonly.aof.1.base.rdb
    appendonly.aof.1.incr.aof
```

These filenames are examples of the format; actual files depend on Redis configuration and activity.

---

# 14. Docker: Running the Project's Services

Now that we understand Redis and its persistence, we can understand why Docker is used to run Redis for this project.

## 14.1 What problem does Docker solve?

Imagine your application needs Redis.

Without a consistent setup, different developers might have:

- Different Redis versions.
    
- Different configurations.
    
- Different installation methods.
    
- Different local environments.
    

Docker helps package and run services in isolated containers using a repeatable configuration.

## 14.2 What is a container?

A container is an isolated environment in which an application runs.

For our project, Docker can run Redis inside a container.

The Redis server runs inside that container, while our Node.js application connects to it.

<div style="border:1px solid #60a5fa;border-radius:14px;padding:15px;background:#eff6ff;color:#1e3a5f;margin:12px 0;"> <div style="text-align:center;font-weight:700;margin-bottom:12px;">Our local development environment</div> <div style="border:2px dashed #60a5fa;border-radius:11px;padding:12px;background:#dbeafe;"> <div style="text-align:center;font-size:12px;font-weight:700;margin-bottom:9px;">YOUR MAC</div> <div style="background:white;border:1px solid #93c5fd;border-radius:8px;padding:12px;text-align:center;margin-bottom:9px;"> <div style="font-size:24px;">💻</div><b>Node.js application</b><div style="font-size:12px;">Runs locally</div> </div> <div style="text-align:center;font-size:20px;">⇄</div> <div style="border:2px solid #60a5fa;border-radius:9px;padding:11px;background:#eff6ff;margin-top:7px;"> <div style="text-align:center;font-size:12px;font-weight:700;margin-bottom:8px;">DOCKER CONTAINER</div> <div style="background:white;border:1px solid #93c5fd;border-radius:8px;padding:12px;text-align:center;"> <div style="font-size:24px;">🗄️</div><b>Redis server</b><div style="font-size:12px;">Stores scheduler data</div> </div> </div> </div> </div>

A container is not a complete separate physical computer. It shares the host operating system's kernel while providing process and resource isolation.

## 14.3 What is a Docker Image?

Before understanding Docker Compose, we need to understand one important concept: **Docker Image**.

We already learned that a container is an isolated environment in which an application runs.

But where does the application inside that container come from?

For example, our project needs a Redis server. We could install Redis manually inside an environment, but Docker provides a simpler and more consistent approach.

Docker uses an **image** as the blueprint for creating a container.

### 14.3.1 What exactly is a Docker image?

A Docker image is a packaged template containing the necessary files, software, and configuration required to run an application.

Think of it like this:

- **Docker Image** = Blueprint or recipe.
    
- **Docker Container** = Running instance created using that blueprint.
    

A blueprint describes what to build. The actual building is the result.

Similarly, a Docker image describes the environment, and a container is created from that image to run the application.

### 14.3.2 Image vs Container

|Docker Image|Docker Container|
|---|---|
|A template used to create containers|A running or stopped instance created from an image|
|Contains the packaged application environment|Runs the application process|
|Does not run by itself|Runs when started|
|Can be used to create multiple containers|Each container is a separate instance|

For our project:

- The Redis image provides the Redis software and its environment.
    
- Docker creates a container from that image.
    
- The Redis server runs inside that container.
    
- Our Node.js application connects to the Redis server.
    

### 14.3.3 Understanding the Redis image used in our project

Open the `docker-compose.yml` file in our repository.

Our Redis service uses:

```
image: redis:7-alpine
```

Let's break this down.

|Part|Meaning|
|---|---|
|`image`|Docker Compose configuration property that specifies which image to use|
|`redis`|Name of the Docker image|
|`7`|Redis major version 7|
|`alpine`|Uses an Alpine Linux-based image variant|

#### What is Redis?

Redis is the software that provides the in-memory data store used by our scheduler.

It stores information such as:

- Jobs waiting to be processed.
    
- Jobs currently being processed.
    
- Delayed jobs.
    
- Failed jobs in the Dead Letter Queue.
    

#### What is Alpine Linux?

Alpine Linux is a lightweight Linux distribution.

The `alpine` image variant is designed to have a relatively small footprint compared with many other image variants.

This helps keep our development environment lightweight.

**Important:** `redis:7-alpine` is the name of the image. It is not the name of the container.

Our container is named:

```
container_name: task-scheduler-redis
```

So the distinction is:

|Concept|Our project|
|---|---|
|Docker Image|`redis:7-alpine`|
|Docker Container|`task-scheduler-redis`|
|Application running inside|Redis server|

### 14.3.4 How does Docker create our Redis container?

Let's follow the process.

<div style="border:2px solid #334155;border-radius:12px;padding:14px;background:#111827;color:#f9fafb;margin:12px 0;"> <div style="text-align:center;font-weight:800;font-size:16px;margin-bottom:12px;">How our Redis container is created</div> <div style="background:#1e293b;border:2px solid #64748b;border-radius:8px;padding:12px;text-align:center;"> <b>Step 1 — Docker Image</b> <div style="margin-top:5px;">redis:7-alpine</div> <div style="font-size:12px;color:#cbd5e1;">Redis software packaged into an image</div> </div> <div style="text-align:center;font-size:22px;margin:7px 0;">↓</div> <div style="background:#1e293b;border:2px solid #64748b;border-radius:8px;padding:12px;text-align:center;"> <b>Step 2 — Docker creates a container</b> <div style="margin-top:5px;">task-scheduler-redis</div> <div style="font-size:12px;color:#cbd5e1;">An isolated environment is created from the image</div> </div> <div style="text-align:center;font-size:22px;margin:7px 0;">↓</div> <div style="background:#064e3b;border:2px solid #10b981;border-radius:8px;padding:12px;text-align:center;"> <b>Step 3 — Redis server runs</b> <div style="margin-top:5px;">Redis listens on port 6379</div> <div style="font-size:12px;color:#d1fae5;">Our Node.js application can connect to it</div> </div> </div>

### 14.3.5 What happens when we run Docker Compose?

When we execute:

```
docker compose up -d
```

Docker Compose reads our `docker-compose.yml` configuration.

If the required Redis image is not already available locally, Docker can download it from a container registry, such as Docker Hub.

Then Docker uses that image to create and start the Redis container.

The simplified process is:

1. Docker Compose reads the configuration.
    
2. Docker checks whether the required image is available locally.
    
3. If necessary, Docker downloads the image.
    
4. Docker creates the container using the image.
    
5. Docker starts the Redis server inside the container.
    
6. Our Node.js application can connect to Redis.
    

The `-d` option means detached mode. It allows the container to run in the background instead of occupying our terminal.

### 14.3.6 Image, Container, and Volume — How are they related?

We have now learned three important Docker concepts.

|Concept|Purpose|In our project|
|---|---|---|
|Image|Blueprint for creating a container|`redis:7-alpine`|
|Container|Environment where Redis runs|`task-scheduler-redis`|
|Volume|Stores persistence data independently of the container's writable layer|`redis_data`|

The image provides Redis software.

The container runs Redis.

The volume helps preserve Redis persistence files.

These three concepts work together, but they serve different purposes.

### 14.3.7 Why do we need Docker Compose?

Now that we understand Docker images and containers, we can understand Docker Compose.

Docker Compose allows us to define and run services using a configuration file.

Our repository contains:

```
docker-compose.yml
```

This file describes the Redis service and its configuration.

For example, a Compose file may define:

- The Redis image.
    
- The container name.
    
- The exposed port.
    
- Environment or command settings.
    
- A named volume for persistent data.
    

Instead of manually creating the Redis container and configuring its settings every time, Docker Compose lets us define the configuration once and reuse it.

This makes our development environment more consistent and easier to start.

## 14.4 What is a Docker volume?

This is an especially important concept.

Suppose Redis stores AOF files inside its container at:

```
/data
```

If those files exist only in the container's writable layer, deleting the container can remove that layer and its data.

We want the data to survive container replacement.

This is why Docker volumes are useful.

A volume is a Docker-managed storage resource that exists separately from the container's writable layer.

## 14.5 Understanding the mount

Imagine this Compose configuration:

```
volumes:
  - redis_data:/data
```

There are two important parts:

|Part|Meaning|
|---|---|
|`redis_data`|Named Docker volume|
|`/data`|Directory inside the Redis container|

Docker mounts the named volume at `/data`.

That means when Redis writes a file under `/data`, the write goes to the mounted volume-backed storage.

It is not a separate copy of the file.

It is not manually moving files from the container to the volume.

The volume is made available at that path.

## 14.6 Visualising the mount

<div style="border:1px solid #8b9cf6;border-radius:14px;padding:15px;background:#f8f9ff;color:#27315b;margin:12px 0;"> <div style="text-align:center;font-weight:700;margin-bottom:12px;">Docker volume mount</div> <div style="border:2px dashed #8b9cf6;border-radius:10px;padding:12px;background:#eef2ff;"> <div style="text-align:center;font-size:12px;font-weight:700;">REDIS CONTAINER</div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:12px;margin-top:8px;text-align:center;"> <b>Redis server</b> <div style="font-size:12px;">Writes persistence files under /data</div> <div style="margin-top:9px;background:#dbeafe;border:1px solid #60a5fa;border-radius:7px;padding:10px;"> <b>/data</b> <div style="font-size:11px;">Mount point inside container</div> </div> </div> <div style="text-align:center;padding:9px;font-weight:700;">↕ Mounted storage</div> <div style="background:#dcfce7;border:1px solid #64a98b;border-radius:8px;padding:12px;text-align:center;"> <div style="font-size:22px;">💽</div><b>Docker named volume: redis_data</b> <div style="font-size:12px;">Storage managed by Docker outside the container's writable layer</div> </div> </div> </div>

## 14.7 What happens when the container is deleted?

The distinction is:

|Action|Container writable layer|Named volume|
|---|---|---|
|Stop container|Remains|Remains|
|Remove container|Removed|Normally remains|
|Recreate container using same volume|New layer|Existing volume can be reused|
|Explicitly remove volume|Not applicable|Volume is removed|

A Docker volume is not a separate physical disk. Its data is stored using the host's available storage.

In a cloud development environment such as Codespaces, the volume is backed by that environment's storage. Do not assume it survives deletion of the entire development environment.

> [!important] Remember this  
> Docker container = where the Redis process runs.
> 
> Docker volume = where Redis persistence files can be stored independently of the container's writable layer.

---

# 15. Understanding the Repository Structure

Now that we understand the architecture, the file structure will make much more sense.

The repository is organised into different files, each responsible for a part of the scheduler.

## 15.1 Root directory

```
node-redis-job-engine/
│
├── public/
├── src/
├── .env.example
├── .gitignore
├── README.md
├── docker-compose.yml
├── package.json
├── package-lock.json
└── tsconfig.json
```

## 15.2 What does each file do?

<div style="border:1px solid #93a4e8;border-radius:13px;padding:14px;background:#f5f7ff;color:#27315b;margin:12px 0;"> <div style="font-weight:700;margin-bottom:10px;">Repository map</div> <div style="background:white;border:1px solid #93a4e8;border-radius:8px;padding:10px;margin-bottom:7px;"> <b>📁 public/</b> <div style="font-size:12px;">Dashboard files, including the UI.</div> </div> <div style="background:white;border:1px solid #93a4e8;border-radius:8px;padding:10px;margin-bottom:7px;"> <b>📁 src/</b> <div style="font-size:12px;">Main TypeScript application code.</div> </div> <div style="background:white;border:1px solid #93a4e8;border-radius:8px;padding:10px;margin-bottom:7px;"> <b>📄 docker-compose.yml</b> <div style="font-size:12px;">Describes the Redis service that Docker Compose runs.</div> </div> <div style="background:white;border:1px solid #93a4e8;border-radius:8px;padding:10px;margin-bottom:7px;"> <b>📄 package.json</b> <div style="font-size:12px;">Project metadata, dependencies, and scripts.</div> </div> <div style="background:white;border:1px solid #93a4e8;border-radius:8px;padding:10px;"> <b>📄 .env.example</b> <div style="font-size:12px;">Example environment variables used to configure the application.</div> </div> </div>

## 15.3 The important files inside src/

```
src/
│
├── types.ts
├── config.ts
├── queue.ts
├── worker.ts
├── retry.ts
├── example.ts
└── server.ts
```

|File|Responsibility|
|---|---|
|`types.ts`|Defines TypeScript types and interfaces|
|`config.ts`|Redis client creation and queue key configuration|
|`queue.ts`|Queue operations, delayed promotion, DLQ, stuck-job recovery|
|`worker.ts`|Worker polling, concurrency, job execution, shutdown|
|`retry.ts`|Retry and backoff logic|
|`example.ts`|Demonstration jobs|
|`server.ts`|Express server, dashboard/API integration, worker startup|

## 15.4 How the files connect

<div style="border:1px solid #8b9cf6;border-radius:14px;padding:14px;background:#f8f9ff;color:#27315b;margin:12px 0;"> <div style="font-weight:700;text-align:center;margin-bottom:12px;">Conceptual file relationship</div> <div style="background:#e0e7ff;border:1px solid #8b9cf6;border-radius:8px;padding:10px;text-align:center;"><b>server.ts</b><div style="font-size:12px;">HTTP entry point and application startup</div></div> <div style="text-align:center;font-size:19px;padding:4px;">↓</div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;text-align:center;"><b>queue.ts</b><div style="font-size:12px;">Job submission and queue management</div></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px;"> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;text-align:center;"><b>config.ts</b><div style="font-size:12px;">Redis configuration</div></div> <div style="background:white;border:1px solid #a5b4fc;border-radius:8px;padding:10px;text-align:center;"><b>types.ts</b><div style="font-size:12px;">Shared type definitions</div></div> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:8px;padding:10px;text-align:center;"><b>worker.ts</b><div style="font-size:12px;">Job execution</div></div> <div style="background:#fee2e2;border:1px solid #e99a9a;border-radius:8px;padding:10px;text-align:center;"><b>retry.ts</b><div style="font-size:12px;">Failure and retry logic</div></div> </div> <div style="font-size:12px;text-align:center;margin-top:10px;">This is a conceptual responsibility map, not a complete import/dependency graph.</div> </div>

A useful distinction:

- `queue.ts` manages where jobs are stored and how they move between queue states.
    
- `worker.ts` retrieves and executes jobs.
    
- `retry.ts` helps determine what happens when execution fails.
    
- `config.ts` provides the Redis connection and queue configuration.
    

There is no separate `promoter.ts` file. The delayed-job promotion logic is in `queue.ts`.

---

# 16. Where We Are in the Learning Journey

We have now built the conceptual foundation for understanding the project.

## 16.1 What we have understood

|Concept|What we learned|
|---|---|
|HTTP request|Message sent by the client|
|HTTP response|Message returned by the server|
|Backend server|Program that handles application requests|
|Endpoint|URL path used to communicate with the backend|
|Database / DBMS|Organised data and software that manages it|
|Job|Unit of background work|
|Producer|Creates and submits jobs|
|Queue|Stores work until it can be processed|
|Redis|In-memory data structure store|
|LIST|Ordered collection|
|ZSET|Sorted set with numerical scores|
|Worker|Retrieves and executes jobs|
|Concurrency|Multiple tasks progressing in overlapping periods|
|BLMOVE|Atomically moves an item between Redis lists and can block|
|DLQ|Holds jobs that have exhausted the retry policy or been moved to failure handling|
|Backoff|Waits before another retry|
|Recovery|Moves orphaned processing jobs back to active|
|Idempotency|Repeating an operation has the same intended final effect|
|AOF|Persistent record of Redis write operations|
|Docker|Runs applications/services in containers|
|Docker volume|Persistent storage separate from the container writable layer|

## 16.2 The entire project in one picture

<div style="border:2px solid #6478d5;border-radius:16px;padding:16px;background:#f8f9ff;color:#26345c;margin:14px 0;"> <div style="font-size:18px;font-weight:800;text-align:center;margin-bottom:5px;">THE DISTRIBUTED JOB SCHEDULER</div> <div style="font-size:12px;text-align:center;color:#59658e;margin-bottom:15px;">From incoming request to completed background work</div> <div style="display:flex;flex-direction:column;align-items:center;gap:5px;"> <div style="width:90%;background:white;border:1px solid #a5b4fc;border-radius:9px;padding:10px;text-align:center;"><b>👤 CLIENT</b><div style="font-size:12px;">Submits a request</div></div> <div>↓</div> <div style="width:90%;background:#e0e7ff;border:1px solid #8b9cf6;border-radius:9px;padding:10px;text-align:center;"><b>🖥️ PRODUCER / BACKEND</b><div style="font-size:12px;">Creates a job and enqueues it</div></div> <div>↓</div> <div style="width:95%;border:2px solid #8b9cf6;border-radius:11px;padding:11px;background:#eef2ff;"> <div style="text-align:center;font-weight:800;">🗄️ REDIS</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:9px;"> <div style="background:white;border:1px solid #a5b4fc;border-radius:7px;padding:9px;text-align:center;"><b>Delayed</b><div style="font-size:11px;">Wait for due time</div></div> <div style="background:white;border:1px solid #a5b4fc;border-radius:7px;padding:9px;text-align:center;"><b>Active</b><div style="font-size:11px;">Ready to run</div></div> <div style="background:white;border:1px solid #a5b4fc;border-radius:7px;padding:9px;text-align:center;"><b>Processing</b><div style="font-size:11px;">Claimed by worker</div></div> <div style="background:white;border:1px solid #a5b4fc;border-radius:7px;padding:9px;text-align:center;"><b>DLQ</b><div style="font-size:11px;">Failed jobs</div></div> </div> </div> <div>↓</div> <div style="width:90%;background:#dcfce7;border:1px solid #86c99c;border-radius:9px;padding:10px;text-align:center;"><b>⚙️ WORKER</b><div style="font-size:12px;">Claims job using BLMOVE</div></div> <div>↓</div> <div style="width:90%;background:white;border:1px solid #86c99c;border-radius:9px;padding:10px;text-align:center;"><b>🔧 JOB HANDLER</b><div style="font-size:12px;">Executes actual business logic</div></div> <div>↓</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;width:90%;"> <div style="background:#dcfce7;border:1px solid #86c99c;border-radius:9px;padding:10px;text-align:center;"><b>✅ Success</b><div style="font-size:11px;">Complete job</div></div> <div style="background:#fee2e2;border:1px solid #e99a9a;border-radius:9px;padding:10px;text-align:center;"><b>❌ Failure</b><div style="font-size:11px;">Retry or DLQ</div></div> </div> </div> <div style="border-top:1px dashed #a5b4fc;margin-top:14px;padding-top:10px;text-align:center;font-size:12px;">Redis persistence and Docker volumes help retain the stored queue data across relevant restarts and container replacement.</div> </div>

## 16.3 What we should study next

We have understood the architecture and the main Redis operations conceptually. The next step is to go deeper into the actual TypeScript implementation.

The next section to inspect is `src/worker.ts`, immediately after the BLMOVE `try/catch` block.

We need to understand:

1. What exactly is `rawJob`?
    
2. What does Redis return from BLMOVE?
    
3. Why does the code need to convert that returned value into a JavaScript object?
    
4. How does the worker identify the correct job handler?
    
5. How does the handler actually get executed?
    
6. What happens after successful execution?
    
7. How does the code handle an execution error?
    

We should inspect the actual lines before explaining them, so that we distinguish the repository's real implementation from illustrative examples.

> [!tip] Learning principle  
> Don't memorise the architecture diagram alone. Be able to explain why every component exists, what problem it solves, and what would go wrong if it were removed.