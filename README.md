# 🚀 Purchase Order Async Processing (Spring Boot)

This project demonstrates how to process an order using both **synchronous** and **asynchronous** operations in a Spring Boot application.

---

## 📌 Overview

When a new order is received:

* ✅ Core operations (inventory + payment) are handled **synchronously**
* ⚡ Additional tasks (notifications, packaging, delivery, etc.) are handled **asynchronously** using Spring's `@Async`

This improves performance and reduces response time for the client.

---

## 🏗️ Tech Stack

* Java 17+
* Spring Boot
* Spring Web
* Spring Async (`@EnableAsync`)
* Lombok

---

## 📂 Project Structure

```
controller/
 └── OrderFulfillmentController.java

service/
 ├── OrderFulfillmentService.java
 ├── InventoryService.java
 └── PaymentService.java

config/
 └── AsyncConfig.java

dto/
 └── Order.java
```

---

## 🔄 Workflow

1. Client sends a POST request to `/orders`
2. System processes:

   * ✔ Inventory check
   * ✔ Payment processing
3. Then triggers async tasks:

   * 📧 Notify user
   * 🏭 Assign vendor
   * 📦 Packaging
   * 🚚 Assign delivery partner
   * 🚛 Dispatch order

---

## ⚙️ Async Configuration

Defined in `AsyncConfig`:

```java
@Bean("asyncTaskExecutor")
public Executor asyncTaskExecutor() {
    ThreadPoolTaskExecutor taskExecutor = new ThreadPoolTaskExecutor();
    taskExecutor.setCorePoolSize(4);
    taskExecutor.setMaxPoolSize(4);
    taskExecutor.setQueueCapacity(150);
    taskExecutor.setThreadNamePrefix("AsyncTaskThread-");
    taskExecutor.initialize();
    return taskExecutor;
}
```

---

## 📡 API Endpoint

### Create Order

**POST** `/orders`

### Request Body

```json
{
  "productId": 1,
  "name": "Laptop",
  "productType": "Electronics",
  "qty": 2,
  "price": 1500.0
}
```

### Response

```json
{
  "productId": 1,
  "name": "Laptop",
  "productType": "Electronics",
  "qty": 2,
  "price": 1500.0,
  "trackingId": "generated-uuid"
}
```

---

## ⚡ Async Methods

These methods run in separate threads:

* `notifyUser()`
* `assignVendor()`
* `packaging()`
* `assignDeliveryPartner()`
* `assignTrailerAndDispatch()`

Each method is annotated with:

```java
@Async("asyncTaskExecutor")
```

---

## 🧠 Key Concepts

### 🔹 Synchronous vs Asynchronous

| Type  | Description                           |
| ----- | ------------------------------------- |
| Sync  | Blocking, runs in main thread         |
| Async | Non-blocking, runs in separate thread |

---

## ⚠️ Important Notes

* Async methods must be called from **outside the class** (Spring proxy requirement)
* `@EnableAsync` must be enabled
* Thread pool should be configured properly for production

---

## ▶️ Run the Project

```bash
mvn spring-boot:run
```

---

## 🧪 Test with cURL

```bash
curl -X POST http://localhost:8080/orders \
-H "Content-Type: application/json" \
-d '{
  "productId": 1,
  "name": "Phone",
  "productType": "Electronics",
  "qty": 1,
  "price": 999.0
}'
```

---

## 📈 Future Improvements

* Add Kafka/RabbitMQ for event-driven architecture
* Add database persistence
* Add order status tracking
* Implement retries for failed async tasks

---

## 👨‍💻 Author

Developed for learning async processing in Spring Boot.
