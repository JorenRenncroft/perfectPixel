

## Testing Strategy

```
      ┌─────────────────────┐
      │  E2E Tests (1%)       │ ← Critical user flows, slow
      ├─────────────────────┤
      │  Integration (19%)    │ ← DB, HTTP, cache, medium speed
      ├─────────────────────┤
      │  Unit Tests (80%)     │ ← Pure logic, fast < 30ms each
      └─────────────────────┘
```

### perfectPixel's split
| Layer | Tool | Speed | Coverage Target |
|-------|------|-------|-----------------|
| Unit | JUnit 5 + Mockito | 30s total | 80% |
| Integration | Testcontainers | 3min | 60% |
| E2E | RestAssured + Selenium | 10min | Critical paths only |

### Example — Unit test
```java
@Test
givenOrderExists_whenProcess_thenTotalCalculated() {
    Order order = new Order(List.of(itemA, itemB));
    assertEquals(129.99, pricingService.calculate(order));
}
```

### Example — Integration test
```java
@Testcontainer @DynamicPropertySource @Test
void givenApi_whenCreateOrder_thenPersisted() {
    // spins up Postgres via Testcontainers
    ResponseEntity<Order> resp = rest.post("/api/v1/orders", order);
    assertEquals(201, resp.getStatusCode().value());
}
```
