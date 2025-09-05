Question : How are APIs designed?

Answer: An API (Application Programming Interface) lets different software systems talk to each other.
Designing an API means planning how requests and responses will flow between a client (user/app) and a server (backend).

in other words

API design involves:

Knowing the purpose

Picking a style (REST/GraphQL/etc.)

Defining endpoints (URLs + HTTP methods)

Using JSON for data

Securing with authentication

Returning proper errors

Writing documentation

Question : What are asynchronous APIs?

First, what is a normal (synchronous) API?

In a synchronous API, the client sends a request and waits for the server to respond.

Example: You order food at a counter and stand there until it’s ready.

👉 If the server is slow, the client is stuck waiting.

2. What is an Asynchronous API?

In an asynchronous API, the client sends a request and doesn’t wait.

The server processes the request in the background and responds later (via callback, event, or notification).

👉 Example: You order food at a restaurant, get a token number, and sit at your table.
When your food is ready, they call your token → you get the result without waiting at the counter.

3. Why do we use Asynchronous APIs?

Useful when the task takes time (file uploads, video processing, payments, etc.).

Frees the client → it can do other work while waiting for the result.

Improves scalability and user experience.

4. Real-world Examples

Payment gateway: You start a payment → the API processes in background → you get notified when payment succeeds.

Video upload (YouTube): You upload a video → API gives you an ID immediately → video processing continues in background → later you get a “Ready to watch” status.

Email sending API: You request to send emails → API responds instantly with “accepted” → emails are delivered later.

5. How it works technically

Client makes request → Server accepts → Server responds with a job ID or acknowledgment.

Later, client checks status OR server sends back a notification (webhook, callback, message queue).

✅ In short:
Asynchronous APIs don’t make you wait for the result immediately.
They let the server finish work in the background and notify you when it’s done.