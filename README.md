# Nostr Notify

A self-hosted notification service for Nostr applications.

Nostr Notify monitors Nostr relays, filters events, and dispatches notifications to registered destinations.

Multiple applications can share a deployment to reduce redundant relay connections and event processing.

Web Push delivery is handled by [Nostr Push](https://github.com/SnowCait/nostr-push). Webhook delivery is planned.

## Status

Under development.

## Documentation

- [Requirements](REQUIREMENTS.md)
- [Architecture](ARCHITECTURE.md)
