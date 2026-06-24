# NotifyOps: Multi-Tenant Notification & Event Delivery Platform

# Requirement Document: 

## 1. Overview

Build a notification infrastructure platform that allows businesses/developers to send, manage, track, and analyse notifications across multiple channels.

The system should work as a multi-tenant SaaS platform where each organisation can sign up, create projects, generate API keys, configure notification channels, manage templates, send notifications through APIs/SDKs, and view delivery analytics from an admin dashboard.

The objective is not just to send basic notifications, but to build a scalable event-driven backend system with queues, workers, retries, rate limits, delivery logs, user preferences, and deployment-ready architecture.

The developer is expected to design the internal implementation, but the final system must follow the functional and architectural guardrails mentioned in this document.

---

## 2. Core Objective

The platform should allow an external application to send notification events like:
For eg:
* Welcome email
* OTP/security alert
* Payment success/failure
* Order update
* Marketing campaign
* In-app alert
* Webhook event delivery

The system should accept the event through an API or SDK, process it asynchronously, apply required rules, deliver it through the selected channel, and expose delivery status/analytics in the admin UI.

---

## 3. User Types

### 3.1 Platform User / Organisation Admin

A user who signs up on the platform and manages their organisation account.

They should be able to:

* Sign up and create an organisation
* Create/manage projects or applications
* Generate and revoke API keys
* Configure notification providers
* Create and manage templates
* View logs, failures, analytics, and usage
* Manage team members, if implemented

### 3.2 End User / Recipient

The actual receiver of notifications.

The platform should maintain recipient-level information where required, such as:

* User ID
* Email
* Phone number
* Push token/device token
* Notification preferences
* Unsubscribe status
* In-app notification inbox

---

## 4. Multi-Tenant SaaS Requirement

The system must support multiple organisations.

Each organisation should have isolated data, including:

* Projects
* API keys
* Templates
* Provider configurations
* Notification logs
* User preferences
* Analytics

Every API request must be mapped to the correct organisation/project using authentication credentials such as API keys or access tokens.

A user from one organisation must not be able to access data belonging to another organisation.

---

## 5. Self Sign-Up Flow

The platform should support self sign-up.

Basic flow:

1. User signs up using email/password.
2. User creates or joins an organisation.
3. A default project/application is created.
4. User can generate API keys for that project.
5. User can create templates and start sending notifications.

Minimum authentication features:

* Signup
* Login
* Logout/token invalidation
* Password hashing
* JWT/session-based authentication
* Organisation/project-based access control

Optional but good to have:

* Email verification
* Forgot password
* Team invitations
* Role-based access control: Owner, Admin, Developer, Viewer

---

## 6. Public API Requirements

The platform should expose REST APIs for external applications to send and manage notifications.

The API should be clean, versioned, and documented.

Suggested base path:

```http
/api/v1
```

### 6.1 Authentication

External API requests should use project-level API keys.

Example:

```http
Authorization: Bearer <PROJECT_API_KEY>
```

The system should validate:

* API key exists
* API key is active
* API key belongs to the correct project/organisation
* API key has permission to perform the requested action

---

## 7. Suggested API Endpoints

The developer may refine exact request/response formats, but the following functional endpoints should exist.

### 7.1 Auth & Organisation APIs

```http
POST /auth/signup
POST /auth/login
POST /auth/logout
GET /auth/me
```

```http
GET /organisations
POST /organisations
GET /organisations/:id
PUT /organisations/:id
```

### 7.2 Project APIs

```http
GET /projects
POST /projects
GET /projects/:id
PUT /projects/:id
DELETE /projects/:id
```

### 7.3 API Key APIs

```http
GET /projects/:projectId/api-keys
POST /projects/:projectId/api-keys
PUT /api-keys/:id/revoke
DELETE /api-keys/:id
```

API keys should be shown only once at the time of creation. Store only the hashed version in the database.

---

## 8. Notification Sending APIs

### 8.1 Send Single Notification

```http
POST /notifications/send
```

Expected use case: Send one notification to one recipient.

Example request:

```json
{
  "recipient": {
    "user_id": "user_123",
    "email": "user@example.com",
    "phone": "+919999999999"
  },
  "channel": "email",
  "template_key": "welcome_email",
  "data": {
    "name": "Deepak",
    "company": "Example Company"
  }
}
```

The API should return quickly with a queued status.

Example response:

```json
{
  "notification_id": "notif_123",
  "status": "queued"
}
```

The actual sending should happen asynchronously through queues/workers.

---

### 8.2 Send Multi-Channel Notification

```http
POST /notifications/send-multi-channel
```

Expected use case: Send notification through more than one channel or choose a fallback channel.

Example:

```json
{
  "recipient": {
    "user_id": "user_123",
    "email": "user@example.com",
    "phone": "+919999999999"
  },
  "channels": ["email", "sms", "in_app"],
  "template_key": "payment_success",
  "data": {
    "amount": "₹2,000",
    "transaction_id": "TXN12345"
  }
}
```

---

### 8.3 Batch Notification API

```http
POST /notifications/batch
```

Expected use case: Send the same or similar notification to multiple recipients.

The system should process batch notifications asynchronously.

---

### 8.4 Scheduled Notification API

```http
POST /notifications/schedule
```

Expected use case: Schedule a notification for a future date/time.

Example:

```json
{
  "recipient": {
    "user_id": "user_123",
    "email": "user@example.com"
  },
  "channel": "email",
  "template_key": "reminder",
  "scheduled_at": "2026-07-01T10:00:00+05:30",
  "data": {
    "name": "Deepak"
  }
}
```

---

### 8.5 Notification Status API

```http
GET /notifications/:id
GET /notifications/:id/delivery-attempts
```

The response should show:

* Current status
* Selected channel
* Provider used
* Attempt count
* Error message, if failed
* Timestamps for queued, sent, delivered, failed, etc.

---

## 9. SDK Requirement

A simple SDK should be provided for at least one language.

Preferred option:

* Node.js/TypeScript SDK

The SDK should allow external applications to call the platform easily without manually constructing HTTP requests.

Example usage:

```ts
const client = new NotifyClient({
  apiKey: "project_api_key"
});

await client.send({
  recipient: {
    user_id: "user_123",
    email: "user@example.com"
  },
  channel: "email",
  template_key: "welcome_email",
  data: {
    name: "Deepak"
  }
});
```

SDK should support:

* Send single notification
* Send batch notification
* Check notification status
* Basic error handling
* Timeout handling
* Idempotency key support

---

## 10. Notification Channels

The system should support at least the following channels:

### Required

* Email
* SMS
* In-app notification
* Webhook delivery

### Optional / Good to Have

* WhatsApp
* Push notification
* Slack/Discord-style webhook

Real paid provider integration is not mandatory for all channels. Mock providers may be used where required, but the architecture should allow real providers to be added later.

Each channel should have a separate provider abstraction so that providers can be changed without rewriting core business logic.

---

## 11. Template Management

The platform should allow organisation users to create and manage templates.

Template fields:

* Template name
* Template key
* Channel
* Subject, where applicable
* Body/content
* Variables/placeholders
* Status: draft/active/inactive
* Version history, if implemented

Example template body:

```text
Hi {{name}}, your payment of {{amount}} was successful.
```

The system should render templates using dynamic data passed in the notification API.

Template APIs:

```http
GET /templates
POST /templates
GET /templates/:id
PUT /templates/:id
DELETE /templates/:id
POST /templates/:id/preview
```

---

## 12. User Preferences

The platform should support recipient-level notification preferences.

A recipient should be able to opt in/out of certain notification categories or channels.

Example preferences:

```json
{
  "user_id": "user_123",
  "email": true,
  "sms": false,
  "in_app": true,
  "marketing": false,
  "transactional": true,
  "security": true
}
```

The notification processing flow should check preferences before sending.

Suggested preference APIs:

```http
GET /recipients/:userId/preferences
PUT /recipients/:userId/preferences
```

---

## 13. In-App Notifications

The platform should support in-app notifications.

Requirements:

* Store in-app notifications in database
* Show unread/read status
* Mark notification as read
* Mark all as read
* Show unread count
* Optional real-time delivery using WebSocket or Server-Sent Events

Suggested APIs:

```http
GET /in-app-notifications
GET /in-app-notifications/unread-count
PUT /in-app-notifications/:id/read
PUT /in-app-notifications/read-all
```

---

## 14. Webhook Delivery

The system should allow an organisation to configure webhook endpoints.

When selected, the platform should send an HTTP request to the configured endpoint.

Webhook requirements:

* Configurable endpoint URL
* Secret/signature support
* Delivery attempts
* Retry on failure
* Status tracking
* Response logging
* Manual retry from admin UI

Suggested APIs:

```http
GET /webhooks
POST /webhooks
PUT /webhooks/:id
DELETE /webhooks/:id
GET /webhooks/:id/deliveries
POST /webhooks/deliveries/:id/retry
```

---

## 15. Asynchronous Processing

Notification sending must not happen directly inside the API request lifecycle.

The system should use a queue/stream-based architecture.

Acceptable choices:

* Redis Queue / BullMQ
* Redis Streams
* Kafka / Redpanda
* RabbitMQ
* Any equivalent production-style message queue

The developer should justify the choice in the README.

There should be separate workers for processing notifications.

At minimum:

* API service
* Notification worker
* Retry worker or scheduled retry mechanism
* Webhook worker, if separated

---

## 16. Retry, Failure Handling and Dead Letter Queue

The system should handle temporary and permanent failures.

Requirements:

* Retry failed notifications automatically
* Store attempt history
* Use backoff between retries
* Stop retrying after max attempts
* Move permanently failed jobs to a dead letter queue/table
* Allow admin to inspect failed jobs
* Allow manual retry from admin UI

Statuses should be clearly tracked.

Suggested statuses:

```text
queued
processing
sent
delivered
failed
retrying
dead_lettered
cancelled
skipped
```

---

## 17. Idempotency and Deduplication

The API should support idempotency keys to avoid duplicate sends.

Example:

```http
Idempotency-Key: payment_success_TXN12345
```

If the same idempotency key is used again for the same project, the system should not create duplicate notifications.

The system should also have basic duplicate protection where reasonable, especially for repeated events sent in a short time window.

---

## 18. Rate Limiting

The platform should support rate limiting.

Rate limits may apply at:

* Organisation level
* Project level
* API key level
* Channel level
* Provider level
* Recipient level

Example:

```text
Maximum 1000 emails/hour for one project
Maximum 5 OTP SMS messages/hour for one recipient
```

Redis or another suitable fast data store may be used for rate limiting.

The developer should decide the exact implementation.

---

## 19. Admin UI Requirements

Build a simple but usable admin dashboard.

The UI does not need to be visually complex, but it should be functional and clean.

Required pages:

### 19.1 Authentication

* Signup
* Login
* Logout

### 19.2 Organisation / Project Management

* View organisation details
* Create/manage projects
* Generate/revoke API keys

### 19.3 Templates

* Create template
* Edit template
* Preview template with sample data
* Activate/deactivate template

### 19.4 Notification Logs

* View all notifications
* Search/filter by recipient, channel, status, template, date
* View delivery attempts
* View error reasons
* Manually retry failed notifications

### 19.5 Dashboard / Analytics

Show basic analytics:

* Total notifications sent
* Successful deliveries
* Failed deliveries
* Pending notifications
* Channel-wise count
* Provider-wise count
* Failure rate
* Retry count
* Dead letter queue count

### 19.6 Webhooks

* Configure webhook endpoints
* View webhook delivery logs
* Retry failed webhook deliveries

### 19.7 Recipient Preferences

* View/update recipient preferences
* View recipient notification history

---

## 20. Data Storage

Use a relational database as the primary database.

Preferred:

* PostgreSQL

The schema should support:

* Organisations
* Users
* Projects
* API keys
* Templates
* Recipients
* Preferences
* Notification events
* Deliveries
* Delivery attempts
* Webhook endpoints
* Dead letter jobs
* Audit logs

Redis or similar may be used for:

* Caching
* Rate limiting
* Queueing
* Temporary deduplication
* WebSocket/session state

---

## 21. Security Requirements

The system should follow basic security practices.

Requirements:

* Passwords must be hashed
* API keys must be stored securely, preferably hashed
* Organisation data must be isolated
* Public APIs must be authenticated
* Admin APIs must require login
* Sensitive environment variables must not be committed
* Input validation should be implemented
* Basic rate limiting should be applied to public APIs
* Webhook signatures should be supported, if webhook delivery is implemented

---

## 22. Observability and Logs

The system should provide enough logs and metrics to debug delivery issues.

Minimum requirements:

* Application logs
* Worker logs
* Delivery attempt logs
* Error logs
* Basic metrics for sent/failed/retried notifications

Good to have:

* Prometheus metrics
* Grafana dashboard
* OpenTelemetry tracing
* Alerting for high failure rate or queue backlog

---

## 23. Deployment Requirement

The final application must be deployed and accessible.

Deployment should include:

* Backend API
* Worker service/services
* Frontend admin UI
* Database
* Redis/queue service
* Reverse proxy or gateway, if required

Minimum acceptable deployment:

* Docker Compose deployment on a VPS/cloud server

Good to have:

* Kubernetes deployment
* Separate API and worker replicas
* Environment-based configuration
* CI/CD pipeline
* Health check endpoints
* Basic monitoring setup

The developer should include deployment instructions in the README.

---

## 24. Health Checks

The backend should expose health check endpoints.

Suggested endpoints:

```http
GET /health
GET /health/db
GET /health/queue
```

These should help verify whether the API, database, and queue are working.

---

## 25. Documentation Requirement

The project should include a README with:

* Project overview
* Tech stack used
* Architecture diagram
* Local setup instructions
* Environment variable list
* API documentation
* SDK usage example
* Deployment instructions
* Queue/worker explanation
* Known limitations
* Future improvements

API documentation may be provided using:

* Swagger/OpenAPI
* Postman collection
* Markdown documentation

---

## 26. Expected Deliverables

The developer should deliver:

1. Backend API code
2. Admin UI code
3. Database schema and migrations
4. Worker implementation
5. Queue integration
6. At least one SDK, preferably Node.js/TypeScript
7. Docker setup
8. Deployment setup/instructions
9. API documentation
10. README with architecture notes
11. Basic analytics dashboard
12. Notification logs and retry mechanism
13. Working deployed URL

---

## 27. Acceptance Criteria

The project will be considered complete when:

* A user can sign up and create an organisation/project.
* A user can generate an API key.
* An external app can send notifications using the API key.
* Notifications are processed asynchronously.
* At least 3 channels are supported, including email, in-app, and webhook/SMS.
* Templates can be created and rendered with variables.
* Delivery status and attempt history are stored.
* Failed notifications are retried.
* Permanently failed notifications are visible in a dead letter view.
* The admin dashboard shows logs and basic analytics.
* Recipient preferences are respected.
* Rate limiting and idempotency are implemented.
* The system is deployed and documented.

---

## 28. Out of Scope for Initial Version

The following are not mandatory in the first version:

* Real WhatsApp Business API integration
* Real SMS provider payment setup
* Billing/subscription system
* Advanced campaign builder
* Advanced segmentation engine
* Drag-and-drop template designer
* Multi-region deployment
* Full enterprise RBAC
* SOC2/ISO-level compliance
* Mobile app

These may be added later as enhancements.

---

## 29. Developer Freedom

The developer is free to decide:

* Exact backend framework
* Exact queue technology
* Exact database schema
* Exact folder structure
* Exact deployment provider
* UI design system
* Internal worker design
* Error handling structure

However, the final system must satisfy the functional requirements, multi-tenant isolation, async processing model, retry/DLQ behaviour, admin visibility, API/SDK usability, and deployment requirements described above.
