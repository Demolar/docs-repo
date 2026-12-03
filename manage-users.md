---
title: Manage users
description: Create, retrieve, and list users in the sample application.
depends_on:
  - src/routes/users.js
  - src/store.js
---

# Manage users

The user routes live in `src/routes/users.js`.

Call `createUser({ email, name })` to add a user. Both fields are required.

```js
import { createUser } from './src/routes/users.js';

const user = createUser({ email: 'ada@example.com', name: 'Ada' });
```

Call `retrieveUser(id)` to read one user. It returns `null` when the ID does not exist.

Call `listUsers()` to read every user.
