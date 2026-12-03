---
title: Retrieve a delivery
description: Look up one delivery and read its status, attempt count, and payload.
depends_on:
  - src/routes/deliveries.js
  - src/store.js
---

# Retrieve a delivery

Call `retrieveDelivery(id)` from `src/routes/deliveries.js` to read one delivery.

The function returns the delivery record or `null` when the ID does not exist.

```js
import { retrieveDelivery } from './src/routes/deliveries.js';

const delivery = retrieveDelivery('dlv_0001');
```

A delivery record has these fields.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | The delivery ID. |
| `event` | string | The event name. |
| `endpoint` | string | The destination URL. |
| `payload` | object | The event body. |
| `status` | string | `pending` or `delivered`. |
| `attempt` | number | The current attempt number. |
| `created` | string | The ISO 8601 creation time. |

Use `listDeliveries()` to read every delivery.
