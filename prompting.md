# Interview Script: AI-Assisted Notification Service Architecture

This document is formatted as a friendly, simple, and elegant flow to help you answer the interview question. It's written from the perspective of a well-prepared student who understands strong software engineering fundamentals.

---

## 1. How I Structure the Prompt

**What to say to the interviewer:**
"I'd provide complete business requirements, technical constraints, scalability expectations, and the expected output format so the AI generates a maintainable and production-oriented design rather than just working code."

*   **Context:** I tell it exactly what we are building (e.g., a backend notification service using Node.js and Express).
*   **Requirements:** I list the core features, like separating the API request from the actual sending mechanism.
*   **Design Constraints:** This is the most important part. I strictly instruct the AI to follow SOLID principles. For example, I will ask it to use the Strategy Pattern so we can easily swap between sending an Email, an SMS, or a Push notification without modifying the core logic (following the Open/Closed Principle).
*   **Expected Output:** I ask for the class structures, interfaces, and core logic, rather than a single massive script.

---

## 2. The Exact Prompt I Would Use

**What to say to the interviewer:**
"If I were building this notification service, here is exactly how I would prompt the AI:"

> **The Prompt:**
> "I am designing a backend Notification Service in Node.js.
> 
> Please generate the Low-Level Design and core code with the following constraints:
> 
> *   **Architecture:** Use a decoupled architecture. The API should accept the request and immediately push it to a message queue (like Redis) so the user doesn't wait for the email to send.
> *   **OOP & SOLID:** Apply the Strategy Pattern. Create a general NotificationService interface, and implement specific classes for EmailSender and SmsSender. The system should be open for extension but closed for modification.
> *   **Error Handling:** Include a fallback mechanism using try-catch blocks and a basic retry logic for network failures.
> *   **Output:** Provide the class design and the background worker function that processes the queue."

---

## 3. Validating the AI-Generated Code

**What to say to the interviewer:**
"Once the AI generates the code, I treat it like a pull request from a peer. I never deploy it blindly. I validate it by checking a few core things:"

*   **Security & Encapsulation:** AI can sometimes be careless with secrets. I check that API keys and SMTP credentials aren't hardcoded and are safely pulled from environment variables. I also verify it didn't suggest outdated or vulnerable packages.
*   **Architectural Compliance:** I verify that the AI actually followed my design constraints. Did it properly use the Strategy Pattern, or did it tightly couple the email logic to the API? If I can't easily swap the email provider out for a new one, the code fails my review.
*   **Queue Logic Verification:** I read through the worker function to ensure messages are handled safely. A message should strictly only be 'acknowledged' and removed from the queue *after* we get a successful response from the email provider, never before.
*   **Testing the 'Unhappy Path':** AI typically writes code for the 'happy path' where everything works perfectly. I manually write unit tests to see how the code behaves if a user passes a null value, an invalid email string, or if the external email server times out.

---

## 4. Ensuring Production-Grade Readiness

**What to say to the interviewer:**
"Before taking this to production, having working code isn't enough. It needs to be stable and reliable. I would ensure these parameters are met:"

*   **Idempotency:** I would implement an idempotency key. If a user double-clicks a 'submit' button, the system should recognize the duplicate request ID and ensure the user only receives one email, not two.
*   **Logging & Alerts:** I would add structured logging and basic health alerts. If an email fails to send, logs should tell us why without exposing sensitive data. If the queue size suddenly spikes, the system should automatically alert the team.
*   **Rate Limiting:** I would protect our API from spam. If a malicious script tries to trigger 10,000 password resets in a minute, the rate limiter would block it to protect our queue and our external email provider limits.
*   **Dead Letter Queue (DLQ):** If a notification fails repeatedly (like a hard-bounced email address), I wouldn't want it to clog up the system trying forever. I'd move it to a 'Dead Letter Queue' for manual review.
*   **Graceful Degradation:** If the external email provider completely crashes, our whole backend shouldn't crash. The system should catch the error, log it, and safely hold the pending notifications in the queue to try again later when the provider is back up.

---

## 5. Scaling to 1 Million Users

**What to say to the interviewer:**
"Scaling to a million users means our system will face high concurrency. We can't handle that synchronously. Here is my approach:"

*   **Asynchronous Processing (Message Queues):** I would rely heavily on an in-memory data store like Redis. When a million requests come in, the Express API simply drops the notification payload into a Redis queue and immediately sends a '200 OK' to the user. This keeps the API incredibly fast and prevents timeouts.
*   **Horizontal Scaling:** Because we decoupled the API from the worker, we can scale them independently. If the queue gets too large, we can spin up multiple background worker nodes to process the Redis queue in parallel.
*   **Database Choice:** For logging the history of sent notifications, a relational database might get bottlenecked with millions of writes. I would use a NoSQL database like MongoDB for high-speed, scalable write operations.
