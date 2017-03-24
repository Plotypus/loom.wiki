The Loom API for WebSockets ("The LAW") defines a protocol for establishing connection with the Loom backend server and manipulating user data to create stories and wikis within the Loom architecture. These pages describe that protocol in great detail to provide you (but mostly us) with comprehensive documentation.

## Connecting

When you first connect to Loom, any messages sent before receiving the acknowledgement will be dropped. The acknowledgement will be formatted as such:

```json
{
  "event": "acknowledged"
}
```

## Reference

| Protocols |
|--------|
| [User Protocol](User-Protocol) |
| [Story Protocol](Story-Protocol) |
| [Wiki Protocol](Wiki-Protocol) |
| [Link Protocol](Link-Protocol) |
| [Statistics Protocol](Statistics-Protocol) |
| [Subscription Protocol](Subscription-Protocol) |