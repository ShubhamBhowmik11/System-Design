Ques - How monoliths are migrated

Defination

Monoliths are usually migrated using the Strangler Fig Pattern → move one feature at a time into microservices until the monolith is gone.
Why migrate from Monolith?

Hard to scale (need to scale whole app even if only one part is slow).

Deployment risk (a small bug can break the whole system).

Difficult for large teams to work independently.

So companies move from Monolith → Microservices (or modular architecture).

🔄 2. Migration Approaches

There are a few ways to do it.

(a) Big Bang Rewrite ❌ (Not recommended)

Throw away the monolith and rewrite everything in microservices at once.

Very risky, takes a long time, high chance of failure.

(b) Strangler Fig Pattern ✅ (Most common)

You don’t kill the monolith immediately.

Instead, you take out one piece at a time (like user login, payments, search) and build it as a microservice.

Slowly, the monolith gets smaller until it disappears.

👉 Analogy: Instead of demolishing a whole old house at once, you replace one wall, then another, while still living in it.

(c) Modular Monolith → Microservices

First, split the monolith into well-defined modules inside the same codebase.

Later, each module is extracted into an independent microservice.

Example: Separate billing, product catalog, order management inside the monolith, then move them out.

⚙️ 3. Steps in Migration

Identify boundaries → Find independent features (user auth, payments, orders).

Extract services → Move one feature out as a separate microservice.

Introduce APIs → Let the monolith talk to the new microservice.

Move gradually → Keep shifting more features.

Decommission monolith → Once all parts are out, retire the old system.

🛠 Tools & Tech

Microservices platform: Docker, Kubernetes

Communication: REST APIs, gRPC, Message Queues (Kafka, RabbitMQ)

Shared Data: Each service usually gets its own database



Monolithic Architecture

Entire application is one big unit (single codebase).

All features (login, payment, product catalog, etc.) are tightly connected.

One database for everything.

👉 Analogy: One big restaurant hall where kitchen, billing, delivery all happen in the same room.

🔹 Microservices Architecture

Application is broken into small, independent services.

Each service (login, payment, product catalog) has its own codebase and database.

Services talk to each other via APIs.

👉 Analogy: A food court → separate counters for pizza, burgers, desserts. Each runs independently.