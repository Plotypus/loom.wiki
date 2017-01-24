The routes in the loom are defined in [`loom/routing.py`](../blob/development/loom/routing.py).

# Routes

| Route | Purpose |
|-------|---------|
| `/ws` | The general access point for accessing [[The LAW Protocol]]. |
| `/ws/demo` | A demonstrative endpoint, which automatically generates a user for you and allows you to make non-permanent changes to experiment with the Loom. |
| `/api/login` | A login endpoint which only supports a `POST` request to complete a login. Sets a secure cookie in the end-user's browser to use for authentication throughout the session. |