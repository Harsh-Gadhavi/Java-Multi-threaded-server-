# Multithreaded Web Server

A custom-built HTTP web server implemented in Java, exploring the core concepts of network programming, concurrency, and performance optimization. This project demonstrates the evolution from a basic single-threaded server to a high-performance multithreaded architecture.

## 🚀 Key Concepts & Technologies

* **Networking:** Sockets, Client-Server Architecture, TCP/IP, HTTP Protocol.
* **Concurrency:** Multithreading, Thread Blocking, Context Switching.
* **Optimization:** ThreadPools, Event Loops.

## 📂 Implementation Details

### 1. Single-Threaded Server
* Handles one request at a time.
* Demonstrates the limitations of blocking I/O (e.g., a slow database query blocks all other users).

### 2. Multithreaded Server
* Spawns a new thread for every incoming request.
* Solves the blocking issue but introduces overhead due to excessive context switching and resource exhaustion under high load.

### 3. ThreadPool Implementation
* Utilizes a fixed pool of threads to handle requests.
* Optimizes resource usage by reusing threads and preventing system overload.
* Includes a performance comparison against single-threaded and unbounded multithreaded approaches.

## 📊 Performance Comparison
This project includes a comparative analysis of:
* **Throughput:** Requests per second handled by each implementation.
* **Latency:** Response time under varying loads.
* **Resource Utilization:** CPU and Memory impact of creating unlimited threads vs. using a ThreadPool.git add README.md