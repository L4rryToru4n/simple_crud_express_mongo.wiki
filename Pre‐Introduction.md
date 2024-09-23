Before diving into the application APIs, there is a concept that needs to be addressed. This concept is named "Distributed System". Paraphrasing from [geeksforgeeks.org](https://www.geeksforgeeks.org/what-is-a-distributed-system/), a distributed system is a collection of many other computer system that are centralized into one by using a distributed system software. While separated, each computer system can be commanded to share its resources and perform task with other system managed by a centralized computer system.

There are common patterns for a distributed system, which in this project is using Command Query Responsibility Segregation (CQRS) pattern. Paraphrasing from [contextneutral.com](https://www.contextneutral.com/implementing-cqrs-pattern-guide-scalable/) - 'Implementing CQRS Pattern with Node.js: A Guide to Scalable and High-Performance Apps', this pattern will
segregate the operations of read and write operations into two distinct service which is commands and queries. The commands will responsible for writing operations while queries will responsible for reading operations.

However, there are pros and cons to this pattern. Referenced from [freecodecamp.org](https://www.freecodecamp.org/news/design-patterns-for-distributed-systems/#heading-command-and-query-responsibility-segregation-cqrs-pattern), the pros are:

- **Code Simplification** – Reduces system complexity by separating writes and reads.
- **Resource Optimizations** – Optimizes resource usage by having a separate database for writes and reads.
- **Scalability** – Improves scalability for reads as you can simply add more database replicas.
- **Reduce Number of Errors** – By limiting the entities that can modify shared data, we can reduce the chances of unexpected modifications of data.

and the cons are:
- **Code Complexity** – Adds code complexity by requiring developers to manage reads and writes separately.
- **Increased Development Time** – This can increase development time and cost (in the beginning only).
- **Additional Infrastructure** – This may require additional infrastructure to support separate read and write models.
- **Increased Latency** – It can cause increased latency when sending high-throughput queries.