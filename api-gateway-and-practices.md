# API Gateway and Microservices Best Practices

## What does an API Gateway do?
An API Gateway provides a single entry point for clients such as a browser or mobile application. It receives incoming API requests and routes each request to the appropriate backend service. It can also support cross-cutting functions such as authentication and rate limiting.

**Example:** When a customer selects **Place Order**, the client sends the request to the API Gateway. The gateway routes it to the Order Service, which coordinates the order workflow and communicates with other services as required.

## Five microservices best practices
1. **Single responsibility:** Each service should own one clear business capability, such as users, restaurants, orders, or delivery.
2. **Loose coupling:** Services should communicate through well-defined APIs or messages and should avoid depending on another service's internal implementation.
3. **Independent deployment:** A service should be buildable, testable, and deployable without requiring every other service to be released at the same time.
4. **Fault isolation:** Handle timeouts and failures so that a problem in one service does not unnecessarily bring down the entire platform.
5. **Independent scaling:** Allocate more instances or resources to services experiencing higher demand instead of scaling every service equally.

## Gateway routing examples
- Account/profile request → User Service
- Restaurant search → Restaurant Service
- Menu lookup → Menu Service
- Cart update → Cart Service
- Place Order → Order Service
- Payment request/status → Payment Service
- Delivery assignment/status → Delivery Service
- Customer order alert → Notification Service
