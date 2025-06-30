## User Story US-122: Trace Checkout End-to-End

**Story**  
As a developer,  
I want to trace a checkout request from API to Kafka,  
So that I can debug issues and understand system flow.

**Value**
Supports Root Cause Analysis, team alignment and observability-driven development.

---

### Service Level Objective Constraints 
- ≥ 99.9% of `POST /checkout` must generate a complete trace (≥ 3 spans)
    - `PlaceOrder()` = root span
    - `prepareOrderItemsAndShippingQuoteFromCart()` = child span
    - `createProducerSpan()` = Kafka publishing span
- Context propagation must be maintained across gRPC and Kafka
---

### Acceptance Criteria
- Root span: created by gRPC var srv = grpc.NewServer(grpc.StatsHandler(otelgrpc.NewServerHandler()),)

- `prepareOrderItemsAndShippingQuoteFromCart()` creates an explicit span using tracer.Start(...)
- Kafka span created in `createProducerSpan()` with semantic attributes (messaging.*)
- Trace context is injected into Kafka headers using `propagator.Inject(...)`
- gRPC clients use `otelgrpc.NewClientHandler()` for propagation
- Semantic attributes (`user.id`, `order.id`, `cart.items.count`) are attached within respective spans