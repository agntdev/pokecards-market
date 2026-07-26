# Pokémon Card Market Bot — Bot specification

**Archetype:** commerce

**Voice:** professional and concise — write every user-facing message, button label, error, and empty state in this voice.

A Telegram-based marketplace for trading physical Pokémon cards with crypto payments. Sellers list items with details like images, condition, and pricing. Buyers browse a feed, search listings, pay via cryptocurrency, and provide shipping addresses. Orders are routed to a central admin channel and seller DMs, with manual payment verification and dispute resolution.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- Pokémon card collectors
- casual buyers/sellers of physical cards

## Success criteria

- Sellers can publish listings with inventory tracking
- Buyers can complete purchases with crypto payment submission
- Orders are notified to admin channel and seller DMs
- Disputes are manually resolved through admin channel

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open main menu for buyers/sellers
- **Create Listing** (button, actor: user, callback: create_listing:start) — Begin listing creation process for sellers
  - inputs: title, images, condition, edition, price, inventory_mode
  - outputs: listing_published, feed_update
- **Browse Feed** (button, actor: user, callback: browse:start) — View newest listings with filters and search
  - inputs: search_term, filters
  - outputs: listing_preview, search_results
- **Buy** (button, actor: user, callback: checkout:start) — Initiate purchase flow for selected listing
  - inputs: quantity, shipping_address, crypto_type, transaction_id
  - outputs: order_confirmation, payment_verification

## Flows

### onboarding
_Trigger:_ /start

1. User selects buyer/seller role
2. Sellers connect profile and optionally add payout address

_Data touched:_ User

### listing_creation
_Trigger:_ create_listing:start

1. Upload images (1-8)
2. Enter card details
3. Set pricing and inventory mode
4. Confirm publication

_Data touched:_ Listing, User

### purchase_flow
_Trigger:_ checkout:start

1. Select quantity
2. Enter shipping address
3. Choose crypto type
4. Submit transaction proof

_Data touched:_ Order, PaymentRecord, Listing

### dispute_resolution
_Trigger:_ dispute:create

1. Buyer opens dispute
2. Admin notified
3. Manual resolution initiated

_Data touched:_ Order, AdminChannel

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User** _(retention: persistent)_ — Buyer or seller profile with roles and optional payout address
  - fields: user_id, role, payout_crypto_address
- **Listing** _(retention: persistent)_ — Card for sale with inventory tracking
  - fields: listing_id, title, images, condition, edition, price_crypto, inventory_mode, shipping_cost
- **Order** _(retention: persistent)_ — Completed transaction with status tracking
  - fields: order_id, buyer_id, listing_id, quantity, payment_record, shipping_address, status
- **PaymentRecord** _(retention: persistent)_ — Crypto transaction verification data
  - fields: transaction_id, amount, crypto_type, status
- **AdminChannel** _(retention: persistent)_ — Central moderation channel for disputes and order tracking
  - fields: chat_id

## Integrations

- **Telegram** (required) — Bot API messaging
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- Configure admin channel notifications
- Approve/dispute resolutions
- Set global listing image limit (default 8)

## Notifications

- Order confirmation to admin channel and seller DM
- Dispute alerts to admin channel
- Payment verification status updates to buyer

## Permissions & privacy

- Collect shipping addresses with user consent
- Store payment records securely for verification
- Only admin can access moderation channel

## Edge cases

- Buyer submits invalid transaction ID
- Seller inventory depleted during purchase
- Dispute without clear resolution path
- Expired or outdated listing in feed

## Required tests

- End-to-end purchase flow from listing to fulfillment
- Dispute escalation to admin channel
- Inventory decrement on successful purchase

## Assumptions

- Sellers will manually verify payments via transaction IDs
- Admin channel is pre-configured by owner
- Crypto price data is static (no real-time conversion)
