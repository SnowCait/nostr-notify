# Architecture

## Responsibilities

| Component | Responsibility |
| --- | --- |
| Client application | Notification permissions, push subscription management, settings synchronization, and notification presentation |
| Nostr Notify | Account and destination management, relay monitoring, event verification, notification filtering, deduplication, content generation, and dispatch |
| Nostr Push | Subscription storage, authentication, Web Push encryption and delivery, and expired subscription removal |
| Browser push service | Delivery of push messages to the client |

See [REQUIREMENTS.md](REQUIREMENTS.md) for functional and operational requirements.

## Deployment

A Nostr Notify deployment can serve multiple applications.

Relay connections, event acquisition, and event verification are shared across applications where possible.

Each application has an independent [Nostr Push](https://github.com/SnowCait/nostr-push) deployment.

Nostr Notify is deployed independently of client applications and Nostr Push.

## Notification flow

```mermaid
flowchart TD
    Relay[Nostr relays] --> Notify[Nostr Notify]
    Notify --> PushA[Nostr Push A]
    Notify --> PushB[Nostr Push B]
    PushA --> ClientA[Application A]
    PushB --> ClientB[Application B]
    Notify -. Future .-> Webhook[Webhook]
```

Nostr Notify receives and verifies events from relays, evaluates the applicable destinations and their filtering settings, deduplicates notifications, generates notification content, and requests delivery.

Nostr Push delivers Web Push messages to the subscriptions associated with the recipient's public key.

## Data ownership

| Data | Scope | Source |
| --- | --- | --- |
| Read relays | Account | Nostr relays |
| Follow list | Account | Nostr relays |
| Follows of follows | Account | Nostr relays |
| Mute settings | Account | Client application |
| Notification destinations | Account | Nostr Notify |
| Filtering settings | Destination | Client application |
| Deduplication records | Destination and event ID | Nostr Notify |
| Web Push subscriptions | Account and endpoint | Nostr Push |

Nostr Notify manages monitored accounts and notification destinations independently of Web Push subscriptions.

Web Push subscription records remain owned by Nostr Push and are not replicated in Nostr Notify.

A Web Push destination represents an account within a single application. Individual browser subscriptions are managed by that application's Nostr Push deployment.

## Relay data

Use account relay lists to determine which read relays to monitor, following [NIP-65](https://github.com/nostr-protocol/nips/blob/master/65.md).

Follow lists and follows of follows are obtained from Nostr relays. Follows of follows are required only when an enabled destination uses the corresponding visibility setting.

Apply the relevant Nostr protocol semantics when processing events and updates.

## Settings synchronization

Clients synchronize mute settings after combining public entries and decrypted private entries.

Synchronize complete mute settings rather than independently maintaining public and private lists or transmitting individual changes.

Notification visibility settings are maintained per destination.

The registered destination settings are authoritative after initialization. Stale local settings must not automatically overwrite them.

Account-level information is shared internally across destinations without exposing private mute information to other applications.

Each destination determines which filtering rules apply. Future webhook destinations are not required to use social graph or mute filtering.

## Web Push payload

Use the [Declarative Web Push](https://w3c.github.io/push-api/#declarative-push-message) format defined by the Push API specification.

Send the same payload to browsers regardless of their support for declarative notifications.

Browsers without Declarative Web Push support display notifications through the application's service worker using the same payload.

Use the existing Push API for subscription management.

Do not require dynamic modification of declarative notifications by service workers.

The notification payload must comply with the existing Nostr Push API limits.

## Delivery integration

Request Web Push delivery using the existing Nostr Push `POST /push` API with bearer-token authentication.

The API completes delivery attempts before returning aggregate `delivered`, `expired`, and `failed` counts.

A delivered count represents acceptance by a browser push service rather than receipt by a device.

The API is not idempotent and does not return results for individual subscriptions. A repeated request may send duplicate notifications to subscriptions that already received a successful delivery attempt.

Do not automatically retry the entire request after partial delivery failures or when the delivery outcome is unknown.

See [Nostr Push architecture](https://github.com/SnowCait/nostr-push/blob/main/ARCHITECTURE.md) for the delivery contract and [RFC 9110, Section 9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) for retry considerations.

## Pending design decisions

- Runtime and hosting environment.
- Relay connection library.
- Persistent storage.
- API contracts and authentication.
- Application registration and authorization.
- Notification destination lifecycle and subscription state synchronization.
- Settings synchronization timing and conflict handling.
- Notification localization.
- Deduplication retention period and implementation.
- Deployment and recovery mechanisms.
- Availability of existing software and libraries that satisfy the requirements.
