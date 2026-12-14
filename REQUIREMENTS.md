# Requirements

## Scope

Nostr Notify monitors Nostr events and dispatches notifications to registered destinations.

- Support shared operation across multiple Nostr applications.
- Initially support Web Push through Nostr Push.
- Support webhooks in a subsequent release.
- Allow only applications approved by the operator.
- Do not require users to provide their Nostr private keys to the service.

## Accounts and destinations

- Monitor accounts with at least one enabled notification destination.
- Stop monitoring accounts when they no longer have any enabled destinations.
- Allow a delay in reflecting changes to monitored accounts.
- Allow each destination to have its own filtering settings.
- Support multiple destinations for the same account.

For Web Push, a destination represents all subscriptions belonging to an account within a single application. Users can enable or disable Web Push independently on each device.

Switching accounts does not automatically remove existing subscriptions.

## Relay monitoring

- Monitor each account's read relays.
- Follow changes to relay lists automatically.
- Share relay connections and subscriptions across accounts and applications where possible.
- Resume monitoring automatically after disconnections.
- Continue monitoring available relays when other relays are unavailable.
- Verify event IDs and signatures.
- Dispatch notifications as promptly as possible.
- Do not notify users of historical events when notifications are first enabled.

Recovering events missed during a disconnection is not required.

## Deduplication

- Do not dispatch duplicate notifications for the same event to the same destination.
- Preserve deduplication across relay reconnections, service restarts, and overlapping deployments.
- Dispatch an event to each applicable destination independently.
- Isolate delivery failures between destinations.

Deduplication records do not need to be retained indefinitely.

## Delivery guarantees

Notification delivery is best-effort. Avoiding duplicate notifications takes priority over avoiding missed notifications.

- Delivery to a device is not guaranteed.
- Temporary notification loss is acceptable.
- Do not automatically retry a delivery request when it may have already resulted in delivery.
- Retry requests only when it is known that no delivery occurred.

## nostter Web Push

### Event eligibility

Support the following event kinds, matching the existing nostter notification feature.

| Kind | Event |
| --- | --- |
| 1 | Short text note |
| 4 | Encrypted direct message |
| 6 | Repost |
| 7 | Reaction |
| 8 | Badge award |
| 42 | Channel message |
| 9735 | Zap receipt |

An event is eligible when:

- Its `p` tags include the recipient's public key.
- Its author is not the recipient.
- It satisfies the notification visibility and mute settings.

Dislike reactions with content `-` are excluded from Web Push notifications.

Channel messages use the same recipient matching rules as other supported events.

### Notification visibility

Support the following visibility settings for each destination:

- Everyone
- Followed users and their follows
- Followed users only

### Mutes

Respect the following account-level mute settings:

- Public keys
- Event IDs
- Keywords
- Kind-specific public keys

Apply both public and private mute entries.

Private mute information may be provided to Nostr Notify after decryption by the client. Do not expose it to other applications or publish it to public relays.

Changes made through other Nostr clients may remain unapplied until nostter synchronizes the updated mute settings.

### Notification content

| Event | Title | Body |
| --- | --- | --- |
| Mention or reply | Sender's name | Event content |
| Repost | Sender and repost action | Original event content |
| Reaction | Sender and reaction action | Target event content |
| Zap | Sender and Zap action | Amount and comment |
| Direct message | Sender and direct message action | None |
| Badge award | Sender and badge award action | Badge name |
| Channel message | Sender's name | Message content |

Display reactions according to their content:

- `+` or an empty string: like.
- `-`: no notification.
- Unicode emoji: reaction including the emoji.
- Custom emoji: generic reaction wording when the emoji cannot be displayed.

Do not require custom image composition for emoji reactions.

Use the sender's profile picture as the notification icon and the application's monochrome logo as the notification badge.

Use the application icon when the sender has no profile picture.

Allow differences in image presentation between browsers and operating systems.

Generate notifications using available information when profile or referenced event information cannot be retrieved.

Use the client's preferred language.

Do not display encrypted direct message content.

Opening a notification navigates to `/notifications`.

### Client behavior

- Use Web Push regardless of whether nostter is currently open.
- Disable existing browser notifications when Web Push is enabled for the same account on the device.
- Retain existing browser notifications when Web Push is disabled.
- Preserve the existing in-app notification list and unread indicators.
- Display individual notifications for eligible events.
- Do not suppress notifications based on activity on another device.

## Security and privacy

- Authenticate and authorize destination management and settings updates.
- Protect private mute information and credentials.
- Do not include private mute information or credentials in logs.
- Do not disclose private account information to other applications.

## Operations

- Operate continuously.
- Recover automatically from failures where possible.
- Tolerate temporary service interruptions.
- Minimize operational costs and manual maintenance.
- Allow independent deployment from client applications and Nostr Push.
- Prefer zero-downtime deployments when supported without unnecessary infrastructure complexity.

## Out of scope for the initial release

- Webhook delivery and webhook-specific filtering.
- Self-service application registration.
- Notification aggregation.
- Notification suppression based on activity or read state on other devices.
- Cross-device removal of previously displayed notifications.
