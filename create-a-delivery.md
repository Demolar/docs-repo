---
title: Create a delivery
description: Send an event to an endpoint, replay a delivery, and mark it delivered.
depends_on:
  - src/routes/deliveries.js
  - src/store.js
---

# Create a delivery

Call `createDelivery({ event, endpoint, payload })` from `src/routes/deliveries.js`.

```js
import { createDelivery } from './src/routes/deliveries.js';

const delivery = createDelivery({
  event: 'invoice.paid',
  endpoint: 'https://example.com/webhooks',
  payload: { invoiceId: 'inv_1042' },
});
```

The function requires `event` and `endpoint`. It returns a delivery record with status `pending` and attempt `1`.

Use `replayDelivery(id)` to send an existing delivery again. The attempt count goes up by one and the status returns to `pending`.

Use `markDelivered(id)` when the endpoint accepts the delivery.
