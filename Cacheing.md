Distributed Caching  -- It is a caching technique where multiple servers share the same cache system to store and retrieve frequently used data, making applications faster, scalable, and consistent.


 What is Distributed Caching?

Now imagine you have a big application (like Amazon, Flipkart, or Netflix) running on many servers.

If each server keeps its own cache, data may be different on each server → inconsistent results.

To solve this, we use a Distributed Cache → a single shared cache system that all servers can use together.





Why do we need it?

Faster performance → instead of hitting the database every time, you get data quickly from cache.

Consistency → all servers see the same cached data.

Scalability → works well even when you have hundreds of servers.



Real-world Example

Suppose Flipkart has 1 million users searching for “iPhone 15”:

If each request goes to the database → very slow and expensive.

With Distributed Cache, the result is stored once in the cache (say, in Redis or Memcached).

Next time, all users get the result directly from cache → much faster.



Common Distributed Caching Tools

Redis

Memcached

Hazelcast


CDN (Content Delivery Network)

A CDN (Content Delivery Network) is a global system of servers that deliver website content from the closest location to the user, making websites faster, more reliable, and more secure.


The Problem

Imagine you open a website that is hosted in the USA, but you are in India.

Your request has to travel all the way to the USA and back → slow loading.

If thousands of people from around the world do this at the same time → the server gets overloaded.


The Solution → CDN (Content Delivery Network)

A Content Delivery Network (CDN) is a system of servers placed in different locations around the world.

These servers store copies of website content (like images, videos, CSS, JavaScript files).

When you visit the site, the CDN gives you the data from the nearest server instead of the original one.

👉 Result: The website loads faster and reduces load on the main server.



Real-world Example

Netflix uses CDN. If you are in India, the movie you stream is delivered from a server near India, not from the USA.

Cloudflare, Akamai, AWS CloudFront are popular CDN providers



Think of a library:

Without CDN: Only one central library in the USA. Everyone around the world travels there to read → slow & crowded.

With CDN: Many small libraries (copies) in different cities. You go to the one closest to you → fast & smooth.

      