---
title: Manage users
description: Create, retrieve, and list users in the sample application.
depends_on:
  - src/routes/users.js
  - src/store.js
---

# Manage users

The user routes live in `src/routes/users.js`.

Call `createUser({ email, name, role, status })` to add a user. The `email` and `name` fields are required. The `role` field is optional and defaults to `member`. The `status` field is optional and defaults to `active`.

```js
import { createUser } from './src/routes/users.js';

const user = createUser({ email: 'ada@example.com', name: 'Ada' });
```

Call `retrieveUser(id)` to read one user. It returns `null` when the ID does not exist.

Call `listUsers()` to read every user.
