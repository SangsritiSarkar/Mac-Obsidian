

> [!abstract] Our learning goal  
> Understand how a Distributed Job Scheduler works from the ground up. We will follow the journey of a job: from a user submitting it, to Redis storing it, to a worker executing it, and finally to success or failure.
> 
> These notes cover what we have learned so far. They are arranged in a story-like order rather than following the repository's file structure.

---

# Table of Contents

## Part 1 — Understanding the problem

1. What is a job?
    
2. Why do we need a Job Scheduler?
    
3. Synchronous vs. asynchronous processing
    
4. What does background processing mean?
    

## Part 2 — Understanding how the application communicates

5. What is a client?
    
6. What is a backend server?
    
7. HTTP request and HTTP response
    
8. What is an endpoint?
    
9. What are Node.js, TypeScript, and Express?
    

## Part 3 — Understanding the architecture

10. The four main components: Producer, Queue, Worker, and Handler
    
11. The complete architecture
    
12. What is Redis?
    
13. What is a Redis client?
    

## Part 4 — Understanding how jobs are stored

14. What is a data structure?
    
15. Redis LIST
    
16. Redis ZSET
    
17. Why does our project need multiple queues?
    
18. Understanding the job lifecycle
    
19. Delayed jobs and the Promoter
    
20. What is atomicity?
    
21. Why does the project use Lua scripts?
    

## Part 5 — Understanding how workers execute jobs

22. What is a Worker?
    
23. What is polling?
    
24. What does BLMOVE do?
    
25. Why do we need a Processing Queue?
    
26. Understanding the BLMOVE code
    
27. What does concurrency mean?
    

## Part 6 — Understanding failures and recovery

28. What happens when a job fails?
    
29. What are retries?
    
30. What is a Dead Letter Queue?
    
31. What happens if a worker crashes?
    
32. What is at-least-once delivery?
    
33. What is idempotency?
    

## Part 7 — Understanding data durability

34. RAM vs. disk storage
    
35. What is Redis persistence?
    
36. RDB snapshots
    
37. AOF — Append Only File
    
38. Understanding `appendfsync`
    
39. Where are Redis persistence files stored?
    

## Part 8 — Understanding Docker and the project environment

40. What is Docker?
    
41. What is a container?
    
42. What is Docker Compose?
    
43. What is a Docker volume?
    
44. What does mounting mean?
    
45. How does Redis data survive container deletion?
    

## Part 9 — Understanding our actual repository

46. Project folder structure
    
47. What each important file does
    
48. How the files work together
    
49. Our local development setup
    
50. What we have learned and what comes next
    

---

# PART 1 — UNDERSTANDING THE PROBLEM

## 1. What is a Job?

Imagine that a user registers on a website.

After registration, the application may need to:

- Save the user's information.
    
- Send a welcome email.
    
- Generate a welcome PDF.
    
- Send a notification.
    
- Update some analytics.
    

Each of these is a separate task that the application needs to perform.

A **job** is simply a unit of work that an application needs to execute.

For example:

```
const job = {
  type: "SEND_WELCOME_EMAIL",
  userId: 101,
  email: "user@example.com"
};
```

This object describes the work that needs to be done.

### Visual: What is a job?

<div style="border:1px solid #64748b;border-radius:14px;padding:16px;margin:12px 0;"> <div style="text-align:center;font-weight:700;margin-bottom:12px;">A JOB = A TASK THAT NEEDS TO BE EXECUTED</div> <div style="display:flex;flex-wrap:wrap;gap:9px;justify-content:center;"> <div style="background:#dbeafe;color:#1e40af;padding:13px;border-radius:9px;text-align:center;flex:1;min-width:105px;">📧<br><b>Send Email</b></div> <div style="background:#dcfce7;color:#166534;padding:13px;border-radius:9px;text-align:center;flex:1;min-width:105px;">📄<br><b>Generate PDF</b></div> <div style="background:#fef3c7;color:#92400e;padding:13px;border-radius:9px;text-align:center;flex:1;min-width:105px;">🔔<br><b>Send Alert</b></div> </div> <div style="text-align:center;margin-top:12px;color:var(--text-muted);">Each task can be represented as a job.</div> </div>

**Important:** A job is not necessarily a person or a process. It is the description of work that needs to happen.

---

## 2. Why do we need a Job Scheduler?

Let's first understand the problem without a scheduler.

Suppose a user clicks the Register button.

The backend needs to save the user's details and send a welcome email.

### Approach A: Do everything before responding

```
app.post("/register", async (req, res) => {
  await saveUser(req.body);

  await sendWelcomeEmail(req.body.email);

  res.send("Registration successful");
});
```

What happens here?

1. The user sends a registration request.
    
2. The backend saves the user.
    
3. The backend waits for the email service.
    
4. Only after the email operation finishes does it respond.
    

The problem is that the email service might be slow.

### Visual: Synchronous approach

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="font-weight:700;text-align:center;margin-bottom:14px;">USER REQUEST</div> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:9px;text-align:center;">👤 User clicks Register</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#e0e7ff;color:#3730a3;padding:12px;border-radius:9px;text-align:center;">🖥️ Backend saves user</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:9px;text-align:center;">📧 Backend waits for email service</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:9px;text-align:center;">✅ HTTP response sent to user</div> <div style="text-align:center;color:var(--text-muted);font-size:13px;margin-top:10px;">The user must wait for the email operation to finish.</div> </div>

### Approach B: Put the email task in the background

Instead, the backend can:

1. Save the user.
    
2. Create an email job.
    
3. Put that job into a queue.
    
4. Respond to the user.
    
5. Let a separate worker send the email later.
    

```
app.post("/register", async (req, res) => {
  await saveUser(req.body);

  await queue.add({
    type: "SEND_WELCOME_EMAIL",
    email: req.body.email
  });

  res.send("Registration successful");
});
```

The email is no longer required to finish before the HTTP response.

### Visual: Background processing

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="font-weight:700;text-align:center;margin-bottom:12px;">USER REGISTRATION</div> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:9px;text-align:center;">👤 User submits registration</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#e0e7ff;color:#3730a3;padding:11px;border-radius:9px;text-align:center;">🖥️ Backend saves user</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:9px;text-align:center;">📦 Email job added to queue</div> <div style="display:flex;gap:10px;margin-top:12px;flex-wrap:wrap;"> <div style="flex:1;min-width:130px;background:#dcfce7;color:#166534;padding:12px;border-radius:9px;text-align:center;">⚡ HTTP response sent<br><b>Quickly</b></div> <div style="flex:1;min-width:130px;background:#ede9fe;color:#5b21b6;padding:12px;border-radius:9px;text-align:center;">⚙️ Worker sends email<br><b>In background</b></div> </div> </div>

The important distinction:

**The HTTP response tells the user that the request was accepted or processed to the stated point. It does not necessarily mean every background task has finished.**

### Why not just send the HTTP response and then send the email?

Good question!

A backend can sometimes start an operation after sending the response. However, this is not a reliable job-processing system by itself.

For example:

- The server might restart.
    
- The process might crash.
    
- The task might be lost before it finishes.
    
- There may be no retry mechanism.
    
- There may be no way to track pending jobs.
    

A queue provides a separate place to store pending work. A worker can retrieve it and process it independently.

That is the problem our project is designed to solve.

---

## 3. What does background processing mean?

Background processing means performing work separately from the immediate user request.

For example:

|Immediate request|Background task|
|---|---|
|Register user|Send welcome email|
|Place order|Generate invoice|
|Upload document|Process document|
|Submit report|Generate analytics|

The user does not need to keep waiting for every additional task.

### Visual: Foreground vs. background

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0;"> <div style="border:1px solid #64748b;border-radius:12px;padding:12px;"> <div style="font-weight:700;text-align:center;">Foreground</div> <div style="background:#dbeafe;color:#1e40af;padding:10px;border-radius:8px;margin-top:10px;text-align:center;">User request</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#e0e7ff;color:#3730a3;padding:10px;border-radius:8px;text-align:center;">Immediate work</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:10px;border-radius:8px;text-align:center;">Response</div> </div> <div style="border:1px solid #64748b;border-radius:12px;padding:12px;"> <div style="font-weight:700;text-align:center;">Background</div> <div style="background:#dbeafe;color:#1e40af;padding:10px;border-radius:8px;margin-top:10px;text-align:center;">Job created</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:10px;border-radius:8px;text-align:center;">Queue stores job</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:10px;border-radius:8px;text-align:center;">Worker executes later</div> </div> </div>

---

# PART 2 — HOW THE APPLICATION COMMUNICATES

Now that we understand why a scheduler is useful, let's understand how a user communicates with a backend application.

## 4. What is a Client?

A client is the application or device that makes a request to a server.

Examples:

- A browser.
    
- A mobile application.
    
- Another backend service.
    
- A command-line program.
    

When you open a website and click a button, your browser often acts as the client.

### Visual

<div style="display:flex;gap:10px;align-items:center;justify-content:center;flex-wrap:wrap;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;border-radius:12px;padding:17px;text-align:center;min-width:110px;"><div style="font-size:25px;">💻</div><b>Client</b><div style="font-size:12px;">Browser</div></div> <div style="text-align:center;color:var(--text-muted);">Request →<br>← Response</div> <div style="background:#dcfce7;color:#166534;border-radius:12px;padding:17px;text-align:center;min-width:110px;"><div style="font-size:25px;">🖥️</div><b>Server</b><div style="font-size:12px;">Backend</div></div> </div>

## 5. What is a Backend Server?

A backend server is a program that runs on a computer and handles requests from clients.

It can:

- Receive requests.
    
- Validate information.
    
- Apply business logic.
    
- Read or write data.
    
- Communicate with other services.
    
- Send responses.
    

For our project, the backend server is built using Node.js and Express.

**Important distinction:**

A server can mean the physical/virtual machine or the software process running on it. In everyday backend development, people often use "server" to mean the running application that accepts requests.

## 6. What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**.

It is a communication protocol used by clients and servers to exchange information.

Think of it as a common language that lets a browser communicate with a backend.

There are two important things:

- HTTP Request — the message sent by the client.
    
- HTTP Response — the reply sent by the server.
    

### Visual: HTTP communication

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="display:flex;justify-content:space-between;gap:10px;"> <div style="text-align:center;flex:1;"><b>CLIENT</b><div style="font-size:12px;color:var(--text-muted);">Browser</div></div> <div style="text-align:center;flex:1;"><b>SERVER</b><div style="font-size:12px;color:var(--text-muted);">Backend</div></div> </div> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:8px;margin-top:14px;text-align:center;">HTTP REQUEST<br><code>POST /register</code><br><small>Registration data</small></div> <div style="text-align:center;padding:8px;">↓ Server processes request ↓</div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:8px;text-align:center;">HTTP RESPONSE<br><code>201 Created</code><br><small>Registration successful</small></div> </div>

### Example request

```
POST /register
Content-Type: application/json

{
  "name": "Alex",
  "email": "alex@example.com"
}
```

Here:

- `POST` is the HTTP method.
    
- `/register` is the requested path.
    
- `Content-Type` tells the server what kind of data is being sent.
    
- The JSON object contains the registration information.
    

### Example response

```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "message": "Registration successful"
}
```

The server is replying that the registration operation succeeded.

## 7. What is an Endpoint?

An endpoint is a particular URL path and HTTP method through which a client communicates with a backend operation.

For example:

```
GET    /jobs
POST   /jobs
GET    /jobs/123
DELETE /jobs/123
```

These represent different operations.

|Method|Meaning|
|---|---|
|GET|Retrieve information|
|POST|Submit or create something|
|PUT|Replace/update something|
|PATCH|Partially update something|
|DELETE|Delete something|

### Visual: Multiple endpoints

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#e0e7ff;color:#3730a3;padding:12px;border-radius:8px;text-align:center;font-weight:700;">BACKEND SERVER</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:12px;"> <div style="background:#dbeafe;color:#1e40af;padding:10px;border-radius:8px;text-align:center;"><b>GET /jobs</b><br><small>List jobs</small></div> <div style="background:#dcfce7;color:#166534;padding:10px;border-radius:8px;text-align:center;"><b>POST /jobs</b><br><small>Create job</small></div> <div style="background:#fef3c7;color:#92400e;padding:10px;border-radius:8px;text-align:center;"><b>GET /jobs/123</b><br><small>View one job</small></div> <div style="background:#fce7f3;color:#9d174d;padding:10px;border-radius:8px;text-align:center;"><b>DELETE /jobs/123</b><br><small>Delete job</small></div> </div> </div>

These are illustrative examples to explain endpoints, not a claim that every one of these exact routes exists in our repository.

## 8. What are Node.js, TypeScript, and Express?

These three technologies have different responsibilities.

### Node.js

Node.js is a JavaScript runtime.

A runtime is an environment that allows a programming language to execute.

JavaScript normally runs inside browsers, but Node.js allows JavaScript to run outside the browser, including on backend servers.

### TypeScript

TypeScript is built on JavaScript and adds static type checking.

For example:

```
let age: number = 25;

age = 30;      // Valid
age = "hello"; // Type error
```

The `: number` tells TypeScript that the variable should contain a number.

### Express

Express is a web framework for Node.js.

A framework provides tools and structure for building applications.

For example:

```
app.get("/jobs", (req, res) => {
  res.send("Here are the jobs");
});
```

Breaking this down:

- `app` is the Express application.
    
- `get()` registers a handler for a GET request.
    
- `"/jobs"` is the endpoint path.
    
- `req` represents the incoming request.
    
- `res` is used to send the response.
    

### Visual: Technology relationship

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:9px;text-align:center;"><b>TypeScript</b><br><small>Language used to write the application</small></div> <div style="text-align:center;padding:5px;">↓ Compiles to JavaScript</div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:9px;text-align:center;"><b>JavaScript</b><br><small>Code that gets executed</small></div> <div style="text-align:center;padding:5px;">↓ Runs inside</div> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:9px;text-align:center;"><b>Node.js</b><br><small>JavaScript runtime</small></div> <div style="text-align:center;padding:5px;">↓ Uses</div> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:9px;text-align:center;"><b>Express</b><br><small>Framework for handling HTTP requests</small></div> </div>

---

# PART 3 — UNDERSTANDING THE ARCHITECTURE

Now we know how a client communicates with a backend. Let's understand the components that make a job scheduler work.

## 9. The Four Main Components

A basic job scheduler has four important components.

### 1. Producer

The Producer creates or submits jobs.

For example, when a user registers, the backend may create a `SEND_WELCOME_EMAIL` job.

### 2. Queue

The Queue stores jobs that are waiting to be processed.

It acts as a waiting area.

### 3. Worker

A Worker retrieves jobs from the queue and executes them.

### 4. Job Handler

The Job Handler contains the actual business logic that performs the work.

For example, the handler might call an email service.

### Visual: The four components

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="display:flex;flex-direction:column;align-items:center;gap:5px;"> <div style="background:#dbeafe;color:#1e40af;padding:13px;border-radius:9px;text-align:center;width:85%;"><b>1. PRODUCER</b><br><small>Creates a job</small></div> <div>↓</div> <div style="background:#fef3c7;color:#92400e;padding:13px;border-radius:9px;text-align:center;width:85%;"><b>2. QUEUE</b><br><small>Stores the job</small></div> <div>↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:13px;border-radius:9px;text-align:center;width:85%;"><b>3. WORKER</b><br><small>Retrieves the job</small></div> <div>↓</div> <div style="background:#dcfce7;color:#166534;padding:13px;border-radius:9px;text-align:center;width:85%;"><b>4. JOB HANDLER</b><br><small>Executes the actual task</small></div> </div> </div>

A simple analogy:

|Component|Analogy|
|---|---|
|Producer|Person placing an order|
|Queue|Waiting line|
|Worker|Person serving the order|
|Handler|The actual work being performed|

## 10. The Complete Architecture

Let's combine what we have learned so far.

<div style="border:1px solid #64748b;border-radius:14px;padding:16px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:9px;text-align:center;"><b>CLIENT</b><br><small>Browser / another application</small></div> <div style="text-align:center;padding:6px;">↓ HTTP request</div> <div style="background:#e0e7ff;color:#3730a3;padding:12px;border-radius:9px;text-align:center;"><b>BACKEND SERVER</b><br><small>Node.js + Express</small></div> <div style="text-align:center;padding:6px;">↓ Creates job</div> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:9px;text-align:center;"><b>QUEUE</b><br><small>Redis stores pending jobs</small></div> <div style="text-align:center;padding:6px;">↓ Worker retrieves job</div> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:9px;text-align:center;"><b>WORKER</b><br><small>Executes job</small></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:9px;text-align:center;"><b>JOB HANDLER</b><br><small>Performs actual work</small></div> </div>

Notice something important:

**The backend server and the worker have different responsibilities.**

The backend receives requests and submits jobs. The worker processes jobs.

They can be separate processes, even though this particular project also has a server that starts a worker.

## 11. What is Redis?

Redis is an in-memory data structure store.

Let's break that down.

- **Data:** Information, such as a job's ID, status, and payload.
    
- **Structure:** The way information is organized.
    
- **In-memory:** Redis primarily keeps its working dataset in RAM.
    
- **Store:** It stores and retrieves information.
    

Redis is often used as a database, cache, message broker, and queue backend.

In our project, Redis is used to store and organize jobs.

### Is Redis a server?

Yes. Redis is software that can run as a server process.

Our Node.js application connects to that Redis server and sends commands.

### Are MySQL, PostgreSQL, and MongoDB also servers?

They are database management systems that commonly run as server processes.

The distinction:

|Term|Meaning|
|---|---|
|Database|Organized collection of data|
|DBMS|Software that manages databases|
|Database server|Running service that accepts database requests|
|Redis|Data structure store that can run as a server|

### Visual: Application and Redis

<div style="display:flex;gap:10px;align-items:center;justify-content:center;flex-wrap:wrap;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:16px;border-radius:10px;text-align:center;flex:1;min-width:120px;"><b>Node.js App</b><br><small>Producer / Worker</small></div> <div style="text-align:center;">↔<br><small>Commands</small></div> <div style="background:#fef3c7;color:#92400e;padding:16px;border-radius:10px;text-align:center;flex:1;min-width:120px;"><b>Redis Server</b><br><small>Stores job data</small></div> </div>

## 12. What is a Redis Client?

A Redis client is the software object or library that allows our application to communicate with Redis.

Our project uses the `ioredis` library.

For example:

```
const redis = new Redis({
  host: "127.0.0.1",
  port: 6379
});
```

Here:

- `Redis` comes from the `ioredis` library.
    
- `new Redis()` creates a Redis client object.
    
- `host` tells it where Redis is running.
    
- `port` tells it which network port to connect to.
    

The Redis client is not Redis itself.

Think of it this way:

- Redis server = the place storing information.
    
- Redis client = the communication tool used by our application.
    

---

# PART 4 — HOW JOBS ARE STORED

Now we understand that Redis stores our jobs. But how exactly does it store them?

To understand that, we need to understand data structures.

## 13. What is a Data Structure?

A data structure is a way of organizing data so that it can be accessed and modified efficiently.

Different structures are useful for different operations.

Examples:

- Array: stores ordered elements.
    
- Stack: follows Last In, First Out.
    
- Queue: commonly follows First In, First Out.
    
- Hash map: stores key-value pairs.
    
- Sorted set: stores unique members ordered by scores.
    

Redis supports several data structures.

Our project mainly uses two:

1. LIST
    
2. ZSET
    

## 14. Redis LIST

A Redis LIST is an ordered collection of elements.

Imagine a line of jobs:

```
Job A → Job B → Job C
```

Redis provides commands to insert and remove elements from either end.

|Command|Meaning|
|---|---|
|LPUSH|Insert at the left|
|RPUSH|Insert at the right|
|LPOP|Remove from the left|
|RPOP|Remove from the right|

### Visual: Redis LIST

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="font-weight:700;text-align:center;margin-bottom:10px;">REDIS LIST</div> <div style="display:flex;gap:5px;align-items:center;justify-content:center;flex-wrap:wrap;"> <div style="background:#dbeafe;color:#1e40af;padding:13px;border-radius:7px;"><b>Job A</b></div> <div style="background:#dbeafe;color:#1e40af;padding:13px;border-radius:7px;"><b>Job B</b></div> <div style="background:#dbeafe;color:#1e40af;padding:13px;border-radius:7px;"><b>Job C</b></div> </div> <div style="display:flex;justify-content:space-between;margin-top:10px;font-size:12px;color:var(--text-muted);"><span>LEFT</span><span>RIGHT</span></div> <div style="text-align:center;margin-top:12px;">LPUSH / LPOP operate on the left.</div> <div style="text-align:center;">RPUSH / RPOP operate on the right.</div> </div>

A LIST is useful when we need to maintain an ordered collection of jobs.

## 15. Redis ZSET

ZSET means **Sorted Set**.

A sorted set stores unique members, each associated with a numerical score.

Redis automatically orders members based on their scores.

For example:

```
Job A → Score: 1000
Job B → Score: 2000
Job C → Score: 3000
```

The score can represent a timestamp.

### Visual: Redis ZSET

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="font-weight:700;text-align:center;margin-bottom:12px;">DELAYED JOBS — SORTED BY SCORE</div> <div style="display:flex;flex-direction:column;gap:8px;"> <div style="display:flex;justify-content:space-between;background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;"><b>Job A</b><span>Score: 1000</span></div> <div style="display:flex;justify-content:space-between;background:#e0e7ff;color:#3730a3;padding:11px;border-radius:8px;"><b>Job B</b><span>Score: 2000</span></div> <div style="display:flex;justify-content:space-between;background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;"><b>Job C</b><span>Score: 3000</span></div> </div> <div style="text-align:center;color:var(--text-muted);font-size:12px;margin-top:10px;">Lowest score appears first.</div> </div>

Why is this useful?

Suppose a job should execute at 10:30 AM.

We can store its scheduled execution timestamp as its score.

The scheduler can then find jobs whose scores are less than or equal to the current time.

## 16. Why Does Our Project Need Multiple Queues?

Our project uses different Redis keys for different stages of a job's lifecycle.

These are the important keys:

|Redis key|Data structure|Purpose|
|---|---|---|
|`scheduler:active`|LIST|Jobs waiting to be processed|
|`scheduler:delayed`|ZSET|Jobs scheduled for later|
|`scheduler:processing`|LIST|Jobs currently claimed by workers|
|`scheduler:dlq`|LIST|Jobs that have permanently failed|

### Visual: Four Redis queues

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;"> <div style="background:#dbeafe;color:#1e40af;padding:13px;border-radius:9px;text-align:center;"><b>ACTIVE</b><br><small>LIST</small><br><small>Ready jobs</small></div> <div style="background:#fef3c7;color:#92400e;padding:13px;border-radius:9px;text-align:center;"><b>DELAYED</b><br><small>ZSET</small><br><small>Future jobs</small></div> <div style="background:#ede9fe;color:#5b21b6;padding:13px;border-radius:9px;text-align:center;"><b>PROCESSING</b><br><small>LIST</small><br><small>Claimed jobs</small></div> <div style="background:#fee2e2;color:#991b1b;padding:13px;border-radius:9px;text-align:center;"><b>DLQ</b><br><small>LIST</small><br><small>Failed jobs</small></div> </div> </div>

These queues are not four separate Redis servers. They are separate Redis keys inside the same Redis service.

## 17. Understanding the Job Lifecycle

Now let's follow one job.

Suppose a user submits a task to generate a report tomorrow.

What happens?

1. The Producer creates a job.
    
2. The job is placed in the delayed queue.
    
3. The scheduler waits until the scheduled time.
    
4. The job is moved to the active queue.
    
5. A worker claims the job.
    
6. The worker executes the handler.
    
7. The job either succeeds or fails.
    

### Visual: Complete job lifecycle

<div style="border:1px solid #64748b;border-radius:14px;padding:16px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>PRODUCER</b><br><small>Creates job</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>DELAYED ZSET</b><br><small>Wait until scheduled time</small></div> <div style="text-align:center;padding:5px;">↓ Due time arrives</div> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>ACTIVE LIST</b><br><small>Ready for a worker</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;text-align:center;"><b>PROCESSING LIST</b><br><small>Worker has claimed the job</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#e0e7ff;color:#3730a3;padding:11px;border-radius:8px;text-align:center;"><b>JOB HANDLER</b><br><small>Executes actual task</small></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:12px;"> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>SUCCESS</b><br><small>Job completed</small></div> <div style="background:#fee2e2;color:#991b1b;padding:11px;border-radius:8px;text-align:center;"><b>FAILURE</b><br><small>Retry or DLQ</small></div> </div> </div>

This is the central story of the entire project.

## 18. Delayed Jobs and the Promoter

What if a job should not execute immediately?

For example:

```
Send reminder after 30 minutes.
```

The job should not enter the active queue immediately.

Instead, it is stored in the delayed ZSET.

Its score represents the time at which it becomes eligible to run.

### What is a Promoter?

The Promoter is the part of the scheduler that checks delayed jobs and moves due jobs into the active queue.

In our repository, this logic is implemented inside `queue.ts`. There is no separate `promoter.ts` file.

### Visual: Delayed job promotion

<div style="border:1px solid #64748b;border-radius:12px;padding:15px;margin:12px 0;"> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:8px;text-align:center;"><b>DELAYED ZSET</b><br><small>Job scheduled for 10:30 AM</small></div> <div style="text-align:center;padding:8px;">⏳ Current time reaches 10:30 AM</div> <div style="background:#e0e7ff;color:#3730a3;padding:12px;border-radius:8px;text-align:center;"><b>PROMOTER</b><br><small>Checks which jobs are due</small></div> <div style="text-align:center;padding:8px;">↓ Moves due job</div> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:8px;text-align:center;"><b>ACTIVE LIST</b><br><small>Job is now ready for a worker</small></div> </div>

### What is `setInterval()`?

The promoter needs to check periodically.

JavaScript provides `setInterval()` to execute a function repeatedly after a specified interval.

Example:

```
setInterval(() => {
  console.log("Checking delayed jobs...");
}, 1000);
```

This runs the callback approximately every 1000 milliseconds, or one second.

It does not mean the job itself is executed every second. It means the scheduler checks for jobs that have become due.

## 19. What is Atomicity?

Atomicity means an operation happens as one indivisible unit from the perspective of other operations.

Imagine moving a job from one Redis list to another.

We want the move to behave as one operation, rather than exposing an intermediate state where the job has disappeared from the first list but has not yet appeared in the second.

### Visual: Non-atomic vs. atomic movement

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0;"> <div style="border:1px solid #64748b;border-radius:10px;padding:11px;"> <b style="color:#b91c1c;">Separate operations</b> <div style="background:#dbeafe;color:#1e40af;padding:9px;border-radius:7px;margin-top:9px;text-align:center;">Remove job</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fee2e2;color:#991b1b;padding:9px;border-radius:7px;text-align:center;">Job temporarily absent</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:9px;border-radius:7px;text-align:center;">Insert job</div> </div> <div style="border:1px solid #64748b;border-radius:10px;padding:11px;"> <b style="color:#166534;">Atomic operation</b> <div style="background:#e0e7ff;color:#3730a3;padding:9px;border-radius:7px;margin-top:9px;text-align:center;">Move job as one operation</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:9px;border-radius:7px;text-align:center;">Job is in destination</div> </div> </div>

Atomicity is especially important when multiple workers or processes are interacting with the same Redis queues.

## 20. Why Does the Project Use Lua Scripts?

Redis supports Lua scripting.

A Lua script can execute multiple Redis commands as one atomic operation.

For example, suppose we need to:

1. Check whether a job is due.
    
2. Remove it from the delayed queue.
    
3. Add it to the active queue.
    

If these steps need to behave as one indivisible operation, a Lua script can perform them together.

### Visual: Lua script inside Redis

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:8px;text-align:center;"><b>Node.js Application</b><br><small>Requests a Lua script to run</small></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:8px;text-align:center;"><b>Redis Executes Lua Script</b></div> <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px;margin-top:10px;"> <div style="background:#ede9fe;color:#5b21b6;padding:9px;border-radius:7px;text-align:center;font-size:12px;">Check job</div> <div style="background:#ede9fe;color:#5b21b6;padding:9px;border-radius:7px;text-align:center;font-size:12px;">Remove job</div> <div style="background:#ede9fe;color:#5b21b6;padding:9px;border-radius:7px;text-align:center;font-size:12px;">Insert job</div> </div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:8px;text-align:center;"><b>Operation completes atomically</b></div> </div>

Redis executes a script without interleaving commands from other clients while that script is running.

**Important:** Atomicity does not mean the entire job handler executes atomically. It only applies to the Redis operation or script being executed.

---

# PART 5 — HOW WORKERS EXECUTE JOBS

We have now stored jobs in Redis. But how does a job actually get executed?

That is the responsibility of a Worker.

## 21. What is a Worker?

A Worker is a program component responsible for retrieving jobs and executing them.

For example, a worker might:

1. Retrieve an email job.
    
2. Read the email address from the job.
    
3. Call the email service.
    
4. Mark the job as completed.
    

### Visual: Worker responsibilities

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>Worker receives job</b></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#e0e7ff;color:#3730a3;padding:11px;border-radius:8px;text-align:center;"><b>Reads job information</b></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;text-align:center;"><b>Finds appropriate handler</b></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>Executes the task</b></div> </div>

## 22. What is Polling?

Polling means repeatedly checking something to see whether new work is available.

A worker needs to know when jobs are ready.

One simple approach is:

```
setInterval(() => {
  checkForJobs();
}, 1000);
```

This checks for jobs repeatedly.

However, frequent polling can create unnecessary requests to Redis when there are no jobs.

Our project uses a Redis blocking command called `BLMOVE`.

## 23. What Does BLMOVE Do?

`BLMOVE` is a Redis command that moves an element from one list to another.

The important part is that it can also block while waiting for an element to become available.

Its general form is:

```
BLMOVE source destination source-side destination-side timeout
```

Let's understand each parameter.

|Parameter|Meaning|
|---|---|
|source|List from which to remove an element|
|destination|List into which to insert it|
|source-side|LEFT or RIGHT end of source|
|destination-side|LEFT or RIGHT end of destination|
|timeout|Maximum time to wait when source is empty|

### Our project's BLMOVE call

```
rawJob = await this.blockingRedis.blmove(
  QUEUE_ACTIVE,
  QUEUE_PROCESSING,
  "LEFT",
  "LEFT",
  this.blockTimeoutSec,
);
```

Let's break it down.

|Code|Meaning|
|---|---|
|`this.blockingRedis`|Redis client used for the blocking command|
|`.blmove()`|Calls Redis BLMOVE|
|`QUEUE_ACTIVE`|Source list|
|`QUEUE_PROCESSING`|Destination list|
|`"LEFT"`|Remove from left of source|
|`"LEFT"`|Insert at left of destination|
|`this.blockTimeoutSec`|Maximum waiting time|
|`await`|Wait for the Promise to settle|
|`rawJob`|Receives the returned job value|

### Visual: What BLMOVE does

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="font-weight:700;text-align:center;margin-bottom:12px;">BEFORE BLMOVE</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;"> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:9px;text-align:center;"><b>ACTIVE</b><br><br>Job A<br>Job B<br>Job C</div> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:9px;text-align:center;"><b>PROCESSING</b><br><br>Empty</div> </div> <div style="text-align:center;padding:12px;"><b>BLMOVE LEFT → LEFT</b></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;"> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:9px;text-align:center;"><b>ACTIVE</b><br><br>Job B<br>Job C</div> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:9px;text-align:center;"><b>PROCESSING</b><br><br>Job A</div> </div> <div style="text-align:center;color:var(--text-muted);font-size:12px;margin-top:10px;">Job A is moved from ACTIVE to PROCESSING.</div> </div>

### Why is BLMOVE useful?

Imagine the worker simply removed a job from ACTIVE using `LPOP`.

What if the worker crashed immediately afterward?

The job would have been removed from ACTIVE but would not have been recorded in PROCESSING.

The scheduler would have lost track of it.

With BLMOVE, the removal and insertion happen atomically.

The job moves from ACTIVE to PROCESSING as one Redis operation.

## 24. Why Do We Need a Processing Queue?

The Processing Queue stores jobs that have been claimed by workers but have not yet completed.

It helps the scheduler distinguish between:

- Jobs waiting to be picked up.
    
- Jobs currently being processed.
    

### Visual: Active vs. Processing

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:14px;border-radius:10px;text-align:center;"> <b>ACTIVE</b> <div style="font-size:12px;margin-top:8px;">Waiting for a worker</div> <div style="margin-top:10px;background:#fff;color:#1e40af;padding:8px;border-radius:7px;">Job B</div> <div style="background:#fff;color:#1e40af;padding:8px;border-radius:7px;margin-top:5px;">Job C</div> </div> <div style="background:#ede9fe;color:#5b21b6;padding:14px;border-radius:10px;text-align:center;"> <b>PROCESSING</b> <div style="font-size:12px;margin-top:8px;">Claimed by a worker</div> <div style="margin-top:10px;background:#fff;color:#5b21b6;padding:8px;border-radius:7px;">Job A</div> </div> </div>

If a worker crashes, the scheduler can inspect the Processing Queue and recover jobs that were left behind.

## 25. Understanding the BLMOVE Code

Let's look at the actual code we inspected in `src/worker.ts`.

```
rawJob = await this.blockingRedis.blmove(
  QUEUE_ACTIVE,
  QUEUE_PROCESSING,
  "LEFT",
  "LEFT",
  this.blockTimeoutSec,
);
```

### What is `this`?

In JavaScript and TypeScript, `this` refers to the current object instance in the relevant method context.

For example:

```
class Worker {
  blockTimeoutSec = 5;

  showTimeout() {
    console.log(this.blockTimeoutSec);
  }
}
```

Here, `this.blockTimeoutSec` means the `blockTimeoutSec` property belonging to the current Worker object.

### What is `await`?

`await` is used inside an asynchronous function to wait for a Promise to settle.

A Promise represents an operation whose result may become available later.

For example:

```
const result = await getData();
```

The current asynchronous function pauses at that line until `getData()` settles.

It does not freeze the entire Node.js application.

### What is `rawJob`?

`rawJob` is the variable receiving the value returned by the Redis command.

The job is stored in Redis in a serialized form, commonly as a string.

The next step in the worker's flow is to turn that stored representation into a usable JavaScript object.

We have not yet completed the detailed inspection of those next lines, so we should study the actual code before making claims about exactly how this repository parses and dispatches each job.

### What happens if BLMOVE throws an error?

The code we inspected continues with:

```
} catch (err: unknown) {
  // Connection error during shutdown is expected — bail out.
  if (this.shuttingDown) return;

  console.error("[Worker] BLMOVE error:", err);

  this.pollTimer = setTimeout(
    () => void this.poll(),
    this.pollIntervalMs * 2
  );

  return;
}
```

Let's understand it.

- `catch` handles an error thrown inside the associated `try` block.
    
- `err: unknown` means TypeScript does not assume the error has a particular type.
    
- `this.shuttingDown` checks whether the worker is shutting down.
    
- `return` exits the current function.
    
- `console.error()` prints the error.
    
- `setTimeout()` schedules a callback to run after a delay.
    
- `this.pollIntervalMs * 2` means the retry delay is twice the configured polling interval.
    
- `() => void this.poll()` is an arrow function that calls `poll()` later.
    

### Visual: Error handling

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>BLMOVE attempted</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fee2e2;color:#991b1b;padding:11px;border-radius:8px;text-align:center;"><b>Error occurs</b></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:10px;"> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>Shutting down?</b><br><small>Yes → Exit poll()</small></div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>Not shutting down</b><br><small>Log error and schedule another poll()</small></div> </div> </div>

## 26. What Does Concurrency Mean?

Concurrency means multiple tasks can make progress during overlapping periods.

For example, imagine two workers:

- Worker 1 processes Job A.
    
- Worker 2 processes Job B.
    

Both jobs can be in progress at the same time.

### Visual: Two workers

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>ACTIVE QUEUE</b><br><small>Job A · Job B · Job C</small></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px;"> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:8px;text-align:center;"><b>WORKER 1</b><br><small>Processing Job A</small></div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:8px;text-align:center;"><b>WORKER 2</b><br><small>Processing Job B</small></div> </div> <div style="text-align:center;color:var(--text-muted);font-size:12px;margin-top:10px;">Both workers can make progress at overlapping times.</div> </div>

Our project has a configurable worker concurrency value.

The default value we inspected is:

```
WORKER_CONCURRENCY=5
```

This is a configuration value, not a guarantee that five jobs will always be running. The actual number of active tasks also depends on available jobs and how the worker is implemented.

### Atomicity vs. concurrency

These terms are different.

|Atomicity|Concurrency|
|---|---|
|An operation is indivisible|Multiple tasks make overlapping progress|
|Example: BLMOVE|Example: two workers processing two jobs|
|Protects an operation from intermediate interleaving|Describes how tasks progress|

---

# PART 6 — FAILURES AND RECOVERY

A real scheduler must handle failures.

A job may fail because:

- An external service is unavailable.
    
- A network request times out.
    
- The job data is invalid.
    
- The worker process crashes.
    

Let's understand what happens.

## 27. What Happens When a Job Fails?

Suppose a worker tries to send an email, but the email service is temporarily unavailable.

The job handler may throw an error.

The scheduler needs to decide what to do next.

Possible outcomes:

1. Retry the job.
    
2. Move it to the Dead Letter Queue after the retry policy is exhausted.
    

### Visual: Job failure

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:8px;text-align:center;"><b>WORKER EXECUTES JOB</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fee2e2;color:#991b1b;padding:12px;border-radius:8px;text-align:center;"><b>JOB FAILS</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:8px;text-align:center;"><b>Retry policy checked</b></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:10px;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>Retry available</b><br><small>Try again later</small></div> <div style="background:#fee2e2;color:#991b1b;padding:11px;border-radius:8px;text-align:center;"><b>No retries left</b><br><small>Move to DLQ</small></div> </div> </div>

## 28. What Are Retries?

A retry means attempting the same job again after a failure.

For example:

```
Attempt 1 → Failed
Attempt 2 → Failed
Attempt 3 → Successful
```

Retries are useful when failures are temporary.

For example, an external service may be temporarily unavailable and become available a few seconds later.

### What is Backoff?

Backoff means waiting before trying again.

Instead of retrying continuously, the scheduler waits for an increasing or otherwise controlled amount of time.

### Exponential backoff

A common strategy is exponential backoff.

The waiting time increases after each failure.

For example:

```
Attempt 1 → Wait 1 second
Attempt 2 → Wait 2 seconds
Attempt 3 → Wait 4 seconds
Attempt 4 → Wait 8 seconds
```

Our project contains retry logic in `retry.ts`, including `calcBackoff()` and `handleFailure()`.

The configured defaults we inspected include:

```
RETRY_BASE_DELAY_MS=1000
RETRY_MAX_DELAY_MS=30000
```

These values mean a base delay of 1000 milliseconds and a maximum delay of 30000 milliseconds. The exact calculation should be understood by reading the implementation of `calcBackoff()`.

## 29. What Is a Dead Letter Queue?

A Dead Letter Queue (DLQ) stores jobs that have failed permanently or exhausted their allowed retries.

It prevents repeatedly retrying a job forever.

For example:

```
Job A → Successful
Job B → Failed → Retry → Successful
Job C → Failed → Retries exhausted → DLQ
```

### Visual: DLQ

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:8px;text-align:center;"><b>JOB EXECUTION</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fee2e2;color:#991b1b;padding:12px;border-radius:8px;text-align:center;"><b>Retries exhausted</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fca5a5;color:#7f1d1d;padding:12px;border-radius:8px;text-align:center;"><b>DEAD LETTER QUEUE</b><br><small>Job is retained for inspection</small></div> </div>

The DLQ is useful because developers can inspect failed jobs and understand why they failed.

## 30. What Happens If a Worker Crashes?

This is one of the most important questions in job scheduler design.

Imagine:

1. A job is moved from ACTIVE to PROCESSING.
    
2. The worker starts executing it.
    
3. The worker crashes before completing it.
    

The job is still present in PROCESSING.

If we never check that queue, the job might remain stuck forever.

Our project has a recovery mechanism called `rescueStuckJobs()`.

It is part of the `Queue` class in `queue.ts`.

The recovery logic moves orphaned processing jobs back to the active queue when the queue is initialized.

### Visual: Crash recovery

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>ACTIVE</b><br><small>Job A</small></div> <div style="text-align:center;padding:6px;">↓ BLMOVE</div> <div style="background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;text-align:center;"><b>PROCESSING</b><br><small>Job A</small></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fee2e2;color:#991b1b;padding:11px;border-radius:8px;text-align:center;"><b>WORKER CRASHES</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>rescueStuckJobs()</b><br><small>Finds jobs left in processing</small></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>ACTIVE</b><br><small>Job A can be processed again</small></div> </div>

This is why the Processing Queue is important.

It gives the scheduler a place to find jobs that were claimed but may not have finished.

## 31. What Is At-Least-Once Delivery?

At-least-once delivery means the system tries to ensure that a job is delivered for processing at least once.

However, a job might be processed more than once.

Consider this:

1. Worker executes Job A successfully.
    
2. The external operation finishes.
    
3. The worker crashes before the scheduler records the job as completed.
    
4. Recovery sees Job A in PROCESSING.
    
5. Job A is moved back to ACTIVE.
    
6. Another worker executes Job A again.
    

The job may run twice.

### Visual: Why duplicate execution can happen

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>Job A starts</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>Actual work succeeds</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fee2e2;color:#991b1b;padding:11px;border-radius:8px;text-align:center;"><b>Worker crashes before completion is recorded</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>Job recovered and retried</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;text-align:center;"><b>Actual work may run again</b></div> </div>

At-least-once delivery improves reliability, but it means handlers should be designed to tolerate duplicate execution.

## 32. What Is Idempotency?

An operation is idempotent if repeating it produces the same intended final result as performing it once.

Example of an idempotent operation:

```
UPDATE orders
SET status = 'CONFIRMED'
WHERE id = 101;
```

Running this repeatedly leaves the order status as `CONFIRMED`.

Example of a non-idempotent operation:

```
UPDATE accounts
SET balance = balance + 100
WHERE id = 101;
```

Running this twice adds 200 instead of 100.

### Visual: Idempotent vs. non-idempotent

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0;"> <div style="border:1px solid #64748b;border-radius:10px;padding:12px;"> <b style="color:#166534;">Idempotent</b> <div style="background:#dcfce7;color:#166534;padding:9px;border-radius:7px;margin-top:9px;">Set status = CONFIRMED</div> <div style="text-align:center;padding:5px;">↓ Repeat</div> <div style="background:#dcfce7;color:#166534;padding:9px;border-radius:7px;">Still CONFIRMED</div> </div> <div style="border:1px solid #64748b;border-radius:10px;padding:12px;"> <b style="color:#b91c1c;">Not naturally idempotent</b> <div style="background:#fee2e2;color:#991b1b;padding:9px;border-radius:7px;margin-top:9px;">Add ₹100</div> <div style="text-align:center;padding:5px;">↓ Repeat</div> <div style="background:#fee2e2;color:#991b1b;padding:9px;border-radius:7px;">Adds another ₹100</div> </div> </div>

This is especially important when building reliable job-processing systems.

---

# PART 7 — REDIS DATA DURABILITY

We now understand how Redis stores jobs and how workers process them.

But there is another important question:

**What happens to our jobs if Redis shuts down?**

To understand that, we need to understand RAM and disk storage.

## 33. RAM vs. Disk Storage

RAM is the computer's working memory.

It is very fast, but its contents are generally lost when the system loses power or the process is stopped.

Disk storage is used to retain data beyond the lifetime of a running process.

### Visual: RAM and disk

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:14px;border-radius:10px;text-align:center;"> <div style="font-size:25px;">⚡</div> <b>RAM</b> <div style="font-size:12px;margin-top:7px;">Fast working memory</div> <div style="font-size:12px;margin-top:7px;">Volatile</div> </div> <div style="background:#dcfce7;color:#166534;padding:14px;border-radius:10px;text-align:center;"> <div style="font-size:25px;">💾</div> <b>Disk</b> <div style="font-size:12px;margin-top:7px;">Persistent storage</div> <div style="font-size:12px;margin-top:7px;">Retains saved data</div> </div> </div>

Redis primarily works with data in memory, but it also supports persistence mechanisms to save data to disk.

## 34. What Is Redis Persistence?

Redis persistence means saving Redis data to disk so it can be reconstructed after a restart.

Redis supports two important persistence approaches:

1. RDB snapshots.
    
2. AOF — Append Only File.
    

## 35. RDB Snapshots

RDB creates snapshots of the Redis dataset at particular points in time.

Imagine Redis takes a picture of its current data.

That snapshot is stored on disk.

### Visual: RDB

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>Redis dataset in RAM</b></div> <div style="text-align:center;padding:7px;">↓ Snapshot</div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>RDB file saved on disk</b></div> <div style="text-align:center;color:var(--text-muted);font-size:12px;margin-top:10px;">A snapshot represents data at a particular point in time.</div> </div>

Potential limitation:

If Redis crashes after a snapshot but before the next snapshot, some newer changes may not be present in the saved snapshot.

## 36. AOF — Append Only File

AOF records write operations so Redis can reconstruct its dataset by replaying them.

For example, imagine Redis receives:

```
SET name Alex
LPUSH scheduler:active job-1
LPUSH scheduler:active job-2
```

These write operations can be recorded in the AOF persistence files.

When Redis restarts, it can replay the recorded operations to reconstruct its data.

### Visual: AOF

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>Redis receives write commands</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>AOF records write operations</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>Persistence files stored on disk</b></div> <div style="text-align:center;padding:6px;">↓ Redis restart</div> <div style="background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;text-align:center;"><b>Redis replays operations</b></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>Dataset reconstructed in RAM</b></div> </div>

### RDB vs. AOF

|RDB|AOF|
|---|---|
|Saves snapshots|Records write operations|
|Represents data at a point in time|Can replay recorded operations|
|May lose changes since the latest snapshot|Durability depends on the fsync policy|

Our project's Docker Compose configuration enables AOF persistence for Redis.

## 37. What Is `appendfsync`?

AOF has a setting called `appendfsync`.

It controls when Redis asks the operating system to synchronize AOF data to storage.

Three common options:

|Setting|Meaning|
|---|---|
|`always`|Request synchronization after every write|
|`everysec`|Request synchronization approximately once per second|
|`no`|Let the operating system decide when to synchronize|

Our project uses the `everysec` policy in its Redis configuration.

### Important clarification

`everysec` does not mean Redis only appends one batch of commands to the AOF every second.

Redis can append operations as they happen. The setting controls the synchronization request to the underlying storage.

`fsync` asks the operating system to synchronize pending file data and relevant metadata to storage.

The actual durability guarantees also depend on the filesystem and storage infrastructure.

## 38. Where Are Redis Persistence Files Stored?

In the Docker configuration, Redis uses `/data` as its persistence directory.

In Redis 7, AOF may use a multipart layout.

For example:

```
/data/
└── appendonlydir/
    ├── appendonly.aof.manifest
    ├── appendonly.aof.1.base.rdb
    └── appendonly.aof.1.incr.aof
```

The exact files depend on Redis configuration and its current persistence state.

The important point is:

**Redis is running with its working dataset in memory, while its persistence files are stored on disk under** `**/data**`**.**

---

# PART 8 — DOCKER AND THE PROJECT ENVIRONMENT

Now we know Redis needs to run somewhere.

We could install Redis directly on our Mac. But our project uses Docker to run Redis in a container.

Let's understand why.

## 39. What Is Docker?

Docker is a platform used to package and run applications in containers.

A container provides an isolated environment for an application and its dependencies.

For example, we can run Redis inside a Docker container without installing the Redis server directly into our Mac's normal application environment.

### Visual: Without Docker vs. With Docker

<div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0;"> <div style="border:1px solid #64748b;border-radius:10px;padding:12px;"> <b>Without Docker</b> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:8px;margin-top:10px;text-align:center;">Your Mac</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:8px;text-align:center;">Redis installed directly</div> </div> <div style="border:1px solid #64748b;border-radius:10px;padding:12px;"> <b>With Docker</b> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:8px;text-align:center;">Your Mac</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:8px;text-align:center;">Docker</div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:8px;text-align:center;">Redis container</div> </div> </div>

Docker makes it easier to run the same service configuration across different development environments.

## 40. What Is a Container?

A container is an isolated environment in which an application runs.

For our project, Redis runs inside a container.

The container includes the Redis application and the environment needed to run it.

A container is not a complete separate physical computer. It shares the host operating system's kernel while using isolation features.

### Visual: Container relationship

<div style="border:2px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="font-weight:700;text-align:center;margin-bottom:12px;">YOUR MAC — HOST MACHINE</div> <div style="border:1px solid #a78bfa;border-radius:10px;padding:13px;background:#ede9fe;color:#5b21b6;"> <b>DOCKER CONTAINER</b> <div style="background:#fff;padding:14px;border-radius:8px;margin-top:10px;text-align:center;color:#334155;"><b>Redis Server</b><br><small>Runs inside the container</small></div> </div> <div style="text-align:center;font-size:12px;color:var(--text-muted);margin-top:10px;">Docker manages the container's lifecycle and isolation.</div> </div>

## 41. What Is Docker Compose?

Docker Compose allows us to define and run multiple services using a configuration file, usually named `docker-compose.yml` or `compose.yaml`.

Our project uses Docker Compose to configure Redis.

For example, a simplified configuration might look like:

```
services:
  redis:
    image: redis:7
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

Let's understand the important parts.

|Configuration|Meaning|
|---|---|
|`services`|Defines services to run|
|`redis`|Name of this service|
|`image`|Redis image used to create the container|
|`ports`|Maps host and container ports|
|`volumes`|Connects persistent storage|
|`redis_data`|Named Docker volume|
|`/data`|Directory inside the container|

## 42. What Is a Docker Volume?

A Docker volume is a storage resource managed by Docker.

Why do we need one?

Remember:

- Redis stores its live dataset in RAM.
    
- Redis persistence files are written under `/data`.
    
- The Redis process runs inside a container.
    

If persistence files exist only in the container's writable layer, deleting the container can delete those files too.

A volume provides storage that is managed separately from the container's writable layer.

### Visual: Container storage vs. volume storage

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="border:1px solid #a78bfa;border-radius:10px;padding:12px;background:#ede9fe;color:#5b21b6;"> <b>REDIS CONTAINER</b> <div style="background:#fff;color:#334155;padding:12px;border-radius:8px;margin-top:10px;text-align:center;"><b>/data</b><br><small>Redis persistence directory</small></div> </div> <div style="text-align:center;padding:8px;">↕ Mounted storage</div> <div style="background:#dcfce7;color:#166534;padding:13px;border-radius:10px;text-align:center;"><b>redis_data</b><br><small>Docker-managed named volume</small></div> <div style="text-align:center;color:var(--text-muted);font-size:12px;margin-top:10px;">The volume exists separately from the container's writable layer.</div> </div>

## 43. What Does Mounting Mean?

This was one of the confusing concepts we discussed, so let's go slowly.

Consider this Compose line:

```
volumes:
  - redis_data:/data
```

It has two sides:

```
redis_data : /data
     ↑          ↑
   Volume    Container path
```

- `redis_data` is the named volume managed by Docker.
    
- `/data` is the directory path inside the Redis container.
    

Mounting means Docker makes the volume's storage available at that directory path inside the container.

It does not mean Docker copies the entire folder into the container every time.

Instead, when Redis writes a file to `/data`, that file is written to the storage provided by the mounted volume.

### A simple analogy

Imagine a room with a door leading to a storage cupboard outside the room.

The room is the container.

The cupboard is the volume.

The door is the mount point.

When someone inside the room opens the door and puts something in the cupboard, the item is stored in the cupboard, not in the room itself.

### Visual: Understanding the mount

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="background:#ede9fe;color:#5b21b6;padding:14px;border-radius:10px;text-align:center;"> <b>REDIS CONTAINER</b> <div style="background:#fff;color:#334155;padding:12px;border-radius:8px;margin-top:10px;"><b>/data</b><br><small>Mount point inside container</small></div> </div> <div style="text-align:center;padding:8px;">↕ Docker mount</div> <div style="background:#dcfce7;color:#166534;padding:14px;border-radius:10px;text-align:center;"> <b>redis_data VOLUME</b> <div style="font-size:12px;margin-top:5px;">Actual persistent storage managed by Docker</div> </div> </div>

## 44. How Does Redis Data Survive Container Deletion?

Let's connect everything.

1. Redis runs inside a Docker container.
    
2. Redis writes its AOF persistence files under `/data`.
    
3. Docker has mounted `redis_data` at `/data`.
    
4. The files are stored in the volume-backed storage.
    
5. The Redis container can be deleted.
    
6. The named volume can still exist independently.
    

### Visual: Container deletion

<div style="border:1px solid #64748b;border-radius:12px;padding:14px;margin:12px 0;"> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:8px;text-align:center;"><b>REDIS CONTAINER</b><br><small>Contains Redis process</small></div> <div style="text-align:center;padding:6px;">↓ Writes persistence files to /data</div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:8px;text-align:center;"><b>redis_data VOLUME</b><br><small>Contains persistent files</small></div> <div style="text-align:center;padding:8px;">↓ Container is deleted</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;"> <div style="background:#fee2e2;color:#991b1b;padding:11px;border-radius:8px;text-align:center;"><b>Container</b><br><small>Deleted</small></div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>Volume</b><br><small>Still exists</small></div> </div> </div>

Important distinction:

Deleting a container does not automatically mean deleting its named volume. However, explicitly removing the volume, or deleting the entire environment that hosts it, can remove the data.

In our Codespaces environment, storage ultimately belongs to that cloud development environment. Do not assume a volume survives deletion of the entire Codespace.

---

# PART 9 — UNDERSTANDING OUR ACTUAL REPOSITORY

Now that we understand the architecture and technologies, let's map them to the actual project files.

## 45. Project Folder Structure

Our repository is:

`1iPluto/node-redis-job-engine`

Its structure looks approximately like this:

```
node-redis-job-engine/
│
├── public/
│   └── index.html
│
├── src/
│   ├── types.ts
│   ├── config.ts
│   ├── queue.ts
│   ├── retry.ts
│   ├── worker.ts
│   ├── example.ts
│   └── server.ts
│
├── .env.example
├── .gitignore
├── README.md
├── docker-compose.yml
├── package.json
├── package-lock.json
└── tsconfig.json
```

## 46. What Does Each Important File Do?

### `types.ts`

Contains TypeScript types and interfaces.

For example, a job type might describe:

- Job ID.
    
- Job name or type.
    
- Payload.
    
- Retry information.
    
- Creation time.
    

A type tells TypeScript what shape an object should have.

### `config.ts`

Contains Redis configuration and queue key constants.

It helps create Redis clients and keeps configuration in one place.

### `queue.ts`

Contains the Queue class.

Important responsibilities include:

- Enqueuing jobs.
    
- Scheduling delayed jobs.
    
- Promoting due jobs.
    
- Handling the Dead Letter Queue.
    
- Recovering stuck jobs.
    

Remember: the promoter logic is in this file, not a separate `promoter.ts`.

### `retry.ts`

Contains retry-related logic.

Important functions we identified:

- `calcBackoff()`
    
- `handleFailure()`
    

### `worker.ts`

Contains the Worker class.

Important responsibilities include:

- Polling for jobs.
    
- Retrieving jobs from Redis.
    
- Processing jobs.
    
- Managing concurrency.
    
- Handling shutdown.
    

We inspected the BLMOVE call in this file.

### `example.ts`

Provides an example of using the scheduler.

It demonstrates different job outcomes, such as successful work and failures.

### `server.ts`

Contains the Express server.

It exposes the backend API and serves the dashboard. It also starts a worker in the project setup we inspected.

### `public/index.html`

Contains the dashboard frontend.

### `docker-compose.yml`

Defines the Redis service and its Docker configuration.

### `package.json`

Contains project metadata, dependencies, and scripts.

### Visual: Repository responsibilities

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:8px;text-align:center;"><b>server.ts</b><br><small>HTTP API / Dashboard / Starts Worker</small></div> <div style="text-align:center;padding:6px;">↓ Uses</div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;"> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:8px;text-align:center;"><b>queue.ts</b><br><small>Queue operations</small></div> <div style="background:#ede9fe;color:#5b21b6;padding:12px;border-radius:8px;text-align:center;"><b>worker.ts</b><br><small>Job execution</small></div> <div style="background:#dcfce7;color:#166534;padding:12px;border-radius:8px;text-align:center;"><b>retry.ts</b><br><small>Retry logic</small></div> <div style="background:#e0e7ff;color:#3730a3;padding:12px;border-radius:8px;text-align:center;"><b>types.ts</b><br><small>Type definitions</small></div> </div> <div style="text-align:center;padding:6px;">↓ Redis communication configured through</div> <div style="background:#dbeafe;color:#1e40af;padding:12px;border-radius:8px;text-align:center;"><b>config.ts</b><br><small>Redis clients and queue keys</small></div> <div style="text-align:center;padding:6px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:12px;border-radius:8px;text-align:center;"><b>REDIS SERVER</b><br><small>Stores the queue data</small></div> </div>

This is a conceptual map of responsibilities. The exact function calls and dependencies should be verified as we inspect each file.

## 47. How Do the Files Work Together?

Let's follow a simple job submission.

1. The client sends an HTTP request.
    
2. `server.ts` receives the request.
    
3. The backend uses queue functionality to create the job.
    
4. `queue.ts` stores it in Redis.
    
5. `worker.ts` retrieves the job.
    
6. The worker executes the appropriate handler.
    
7. `retry.ts` helps handle failures.
    
8. `queue.ts` supports queue transitions and recovery.
    

### Visual: Repository execution flow

<div style="border:1px solid #64748b;border-radius:14px;padding:15px;margin:12px 0;"> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>CLIENT</b></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#e0e7ff;color:#3730a3;padding:11px;border-radius:8px;text-align:center;"><b>server.ts</b><br><small>Receives HTTP request</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>queue.ts</b><br><small>Enqueues job</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>REDIS</b><br><small>Stores job</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;text-align:center;"><b>worker.ts</b><br><small>Retrieves and executes job</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>JOB HANDLER</b><br><small>Performs actual task</small></div> <div style="text-align:center;padding:5px;">↓ Failure, if any</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>retry.ts / queue.ts</b><br><small>Retry or DLQ handling</small></div> </div>

---

# PART 10 — OUR LOCAL DEVELOPMENT SETUP

We are now moving from understanding the system to running it on our own Mac.

## 48. What Is a Development Environment?

A development environment is the collection of tools and software needed to build and run an application.

For this project, we need:

|Tool|Why we need it|
|---|---|
|Node.js|Runs the backend application|
|npm|Installs JavaScript/TypeScript dependencies|
|Git|Downloads and tracks source code|
|VS Code|Code editor|
|Docker Desktop|Runs Redis in a container|
|Redis|Stores job data|

## 49. What Have We Installed?

Our local Mac setup has reached the following state.

|Tool|Status|
|---|---|
|Node.js|Installed|
|npm|Installed|
|Git|Installed|
|Docker Desktop|Installed and running|
|VS Code|Installed|
|GitHub Copilot CLI|Installed|

We also:

- Created a `Projects` folder.
    
- Cloned the repository.
    
- Opened it in VS Code.
    
- Opened the project folder in the editor.
    

Our local project path is:

```
/Users/sangsritisarkar/Projects/node-redis-job-engine
```

## 50. What Have We Not Done Yet?

At the time of these notes:

- Project dependencies have not yet been installed.
    
- The local `.env` file has not yet been configured.
    
- The Redis Docker container has not yet been started.
    
- The application has not yet been run locally.
    

We should complete these steps one at a time rather than running everything without understanding it.

---

# FINAL REVISION — THE ENTIRE PROJECT IN ONE STORY

Imagine a user submits a task.

The backend receives the HTTP request and creates a job.

If the job should execute later, it is stored in the delayed ZSET. When its scheduled time arrives, the promoter moves it into the active LIST.

If the job is ready immediately, it can enter the active LIST directly.

A worker uses BLMOVE to atomically move the job from the active LIST into the processing LIST.

The worker then executes the job handler.

If the job succeeds, it is completed.

If the job fails, retry logic decides whether to try again. If retries are exhausted, the job is moved to the Dead Letter Queue.

If a worker crashes while a job is in processing, recovery logic can move stuck jobs back to the active queue.

Redis persistence helps preserve queue data across Redis restarts. Docker runs Redis in a container, while a named volume keeps persistence files separate from the container's writable layer.

### The complete mental model

<div style="border:1px solid #64748b;border-radius:16px;padding:16px;margin:14px 0;"> <div style="text-align:center;font-weight:800;font-size:16px;margin-bottom:14px;">DISTRIBUTED JOB SCHEDULER</div> <div style="background:#dbeafe;color:#1e40af;padding:11px;border-radius:8px;text-align:center;"><b>1. CLIENT</b><br><small>Sends request</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#e0e7ff;color:#3730a3;padding:11px;border-radius:8px;text-align:center;"><b>2. BACKEND / PRODUCER</b><br><small>Creates job</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#fef3c7;color:#92400e;padding:11px;border-radius:8px;text-align:center;"><b>3. REDIS QUEUES</b><br><small>Delayed → Active → Processing</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#ede9fe;color:#5b21b6;padding:11px;border-radius:8px;text-align:center;"><b>4. WORKER</b><br><small>Claims job using BLMOVE</small></div> <div style="text-align:center;padding:5px;">↓</div> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>5. JOB HANDLER</b><br><small>Executes actual work</small></div> <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px;"> <div style="background:#dcfce7;color:#166534;padding:11px;border-radius:8px;text-align:center;"><b>SUCCESS</b><br><small>Job completed</small></div> <div style="background:#fee2e2;color:#991b1b;padding:11px;border-radius:8px;text-align:center;"><b>FAILURE</b><br><small>Retry / DLQ</small></div> </div> <div style="border-top:1px dashed #64748b;margin-top:12px;padding-top:12px;text-align:center;font-size:13px;"><b>Reliability layer</b><br>Crash recovery · At-least-once delivery · Idempotency · Redis persistence · Docker volume</div> </div>

---

# OUR LEARNING CHECKPOINT

## Concepts we have covered

- What a job is
    
- Why background processing is needed
    
- Synchronous vs. asynchronous processing
    
- Client, backend server, HTTP request, HTTP response
    
- Endpoints and Express
    
- Node.js and TypeScript
    
- Producer, Queue, Worker, Job Handler
    
- Redis and Redis clients
    
- Redis LIST and ZSET
    
- Active, Delayed, Processing, and DLQ queues
    
- Delayed jobs and the Promoter
    
- Atomicity and Lua scripts
    
- BLMOVE and blocking behavior
    
- Processing Queue
    
- Concurrency
    
- Retries and backoff
    
- Dead Letter Queue
    
- Crash recovery
    
- At-least-once delivery and idempotency
    
- RAM, disk, RDB, AOF, and fsync
    
- Docker, containers, Compose, volumes, and mounts
    
- Main repository file responsibilities
    
- Initial local development setup
    

## What we should study next

The next step is to return to the actual code in `src/worker.ts` and continue from the lines immediately after the BLMOVE `try/catch` block.

We should understand, in order:

1. What exactly is stored in `rawJob`?
    
2. How is the Redis string converted into a JavaScript object?
    
3. How does the worker identify which job handler should run?
    
4. How is that handler invoked?
    
5. What happens after successful execution?
    
6. How does the worker acknowledge or remove a completed job?
    

We should inspect the actual code for each step before drawing conclusions.

> [!important] Remember the central idea  
> A Job Scheduler is not simply a queue.
> 
> It is a system that accepts jobs, stores them, decides when they are ready, assigns them to workers, executes them, and handles failures so that work is not easily lost.