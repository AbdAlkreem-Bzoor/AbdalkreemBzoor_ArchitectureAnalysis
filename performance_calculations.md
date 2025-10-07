# Performance Analysis and Calculations

some of the assumptions (that aren't in the requirements) is based on gut feeling and some random google search :)

---

## Company A: Real-time Chat Platform (Single-Threaded)

**Assumptions:**

- The system runs on 8 cores (so 8 processes).
- Database takes between **10ms to 200ms** to respond.
- Message logic is very fast (less than 5ms).
- The main limit here is the database speed.

### **Throughput**

- Since the system waits for the database most of the time, the database speed is what really matters.
- If we have **10,000 users** and each sends **2 messages per minute**, that means:  
  `10,000 * 2 / 60 = around 333 messages per second`.
- So if the database can handle at least 333 queries per second (most databases can do much more), the system will be fine.

### **Latency**

- Latency = Application time + Database time  
  = `<5ms + (10ms to 200ms)`
- So normally it’s around **10-45ms**, which is good and below 50ms.
- At busy times, it could go up to **200ms**, depending on the database.

### **Resource Usage**

- **CPU:** Not heavily used because it waits for I/O. Probably around **15-25%** usage.
- **Memory:**
  - App itself takes about **500MB**.
  - Each WebSocket connection also takes some memory, so with **10,000 users**, that adds up (depends on how big each connection is).

### **Scalability**

This system can scale by adding more servers. Each new instance helps until the database becomes the main slow part.

---

## Company B: Image Processing Service (Multi-Threaded)

**Assumptions:**

- Uses 16 threads (1 per CPU core).
- Each image takes between **2 to 10 seconds** to process.
- Each image uses about **2GB** of memory, so the server needs at least **32GB RAM**.

### **Throughput**

- Throughput = Number of cores / Time per task  
  `= 16 / 6 seconds (average)`  
  So it can handle about **2 to 3 images per second**.

### **Latency**

- One image takes around **6 seconds** to process on average.
- In worst cases, maybe **10 seconds**.
- If more than 16 images come at once, the extras will wait in a queue, so their time will be longer.

### **Resource Usage**

- **CPU:** When processing 16 images, all cores are busy. Usage will be almost **100%**.
- **Memory:**  
  `16 * 2GB = 32GB` needed.  
  So at least **32GB RAM** is required to avoid crashes.

### **Scalability**

The system scales easily by adding more CPU cores and RAM. If we had 32 cores, the system could handle twice as many images at the same time.

---

## Company C: E-commerce API Gateway (Multiplexing)

**Assumptions:**

- Each request takes about **1ms** CPU time.
- The microservices it talks to take about **300ms** on average.
- The gateway runs on **4 cores (4 processes)**.

### **Throughput**

- One core can handle around `1000ms / 1ms = 1000 requests per second (RPS)`.
- For 4 cores, that’s `1000 * 4 = 4000 RPS`.
- So it can handle about **4000 requests/second**.  
  Normal traffic (1000 RPS) is fine, but at **5000 RPS** it might start slowing down.

### **Latency**

- Latency mainly depends on the microservices it calls.  
  `Latency = microservice time + gateway time`
- So it’s between **100ms and 500ms**, plus a tiny bit from the gateway (1ms).
- Total: around **101ms to 501ms** in most cases.

### **Resource Usage**

- **CPU:**  
  At 1000 RPS → about **25% usage**  
  At 5000 RPS → **100% usage** (fully loaded)
- **Memory:**
  - Base memory: **1GB**
  - For in-progress requests: around **125MB**  
    So total around **1.2GB**, which is not too high.

### **Scalability**

The gateway can handle more traffic by adding more cores or servers. But latency will still depend on the downstream microservices.

---
