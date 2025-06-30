## User Story US-121: Checkout Completion

**Story**  
As a logged-in user,  
I want to complete my purchase by submitting my cart,  
So that I can buy items from the Astronomy Shop.

**Value**  
Delivers core e-commerce functionality, critical to revenue.

---

### Service Level Objective Constraints
- `POST /checkout` must respond in **< 200ms at p95**
- Overall success rate must be **≥ 99.5%** (2xx responses / all responses)
- Must emit spans with `user.id`, `order.id` and `order.amount`

---

### Acceptance Criteria
- HTTP 200 on success, 4xx/5xx on failure — via `status.Errorf(...)` returns in PlaceOrder()
- Latency metric visible via Prometheus spanmetrics — collected from the root span of PlaceOrder()
- Trace includes:
    - `app.user.id` → span.SetAttributes(...) in PlaceOrder()
    - `app.order.id` → generated via uuid.NewUUID() and attached to span
    - `app.order.amount` → calculated from money.Sum(...) and set on span
    - `app.payment.transaction.id` → emitted via span.AddEvent("charged", ...)
