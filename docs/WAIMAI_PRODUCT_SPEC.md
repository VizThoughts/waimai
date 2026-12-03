# Waimai (外卖) — Product Specification

**Tagline:** Good food. Delivered.  
**Initial market:** Auckland, New Zealand  
**Primary languages:** English and Simplified Chinese  
**Currency:** New Zealand dollars (NZD)

## 1. Product purpose

Waimai is an Auckland-first online food ordering marketplace built on the open-source NextOrders Food storefront. It aims to help customers discover local restaurants, browse menus, and place delivery or pickup orders through a bilingual experience.

The initial release is a demonstrator and pilot foundation, not a claim of a production-ready marketplace.

## 2. Customer experience

The planned customer journey is:

1. Select or confirm an Auckland delivery area.
2. Discover participating restaurants and browse their menus.
3. View item descriptions, options, prices, and availability.
4. Add items to a persistent cart and review the order.
5. Choose delivery or pickup and provide the required fulfilment details.
6. Submit the order and receive a clear order reference and status.

Prices are displayed in NZD. The interface should support English and Simplified Chinese, with language selection readily accessible.

## 3. Restaurant experience (planned)

Restaurant-facing capabilities will be introduced incrementally:
- Maintain restaurant profile, opening hours, delivery coverage, and contact details.
- Create and update menu categories, items, options, prices, and availability.
- Receive and manage incoming orders.
- Update preparation and fulfilment status.

## 4. Technical approach

The upstream NextOrders project separates its storefront from the business backend through the Food Schema API contract. Waimai must therefore provide or connect a persistent backend that implements the required contract.

Proposed hosting direction:
- **Cloudflare Workers:** application/API hosting where compatible with the Nuxt deployment target.
- **Cloudflare D1:** relational persistence for restaurants, menus, customers, and orders.
- **Cloudflare R2:** storage for restaurant and menu images.
- **GitHub:** source control and automated deployment.
- **Payment provider:** to be selected before real payments are enabled.

The upstream Essence service is an example backend. Its in-memory order storage is suitable for demonstration only; it must not be treated as durable production order storage.

## 5. Core data domains

The backend is expected to model at least:
- Restaurants and restaurant locations
- Opening hours and service areas
- Menu categories, products, modifiers, and availability
- Customers and delivery addresses
- Carts and orders
- Order line items, pricing snapshots, and fulfilment details
- Payment references and payment status
- Order status history

Order records should preserve the item names, quantities, and prices agreed at checkout rather than relying on subsequently edited menu data.

## 6. Non-functional requirements

- Mobile-first, responsive customer experience.
- Server-side rendering and search-engine-friendly restaurant pages.
- Consistent NZD formatting and clear tax/fee presentation.
- Accessible navigation and forms.
- Input validation, secure authentication, and role-based access for restaurant operations.
- Persistent order storage, backups, error monitoring, and audit-relevant status history before launch.
- Privacy-conscious handling of customer names, contact details, and delivery addresses.
- No real payment collection until payment, refund, security, and operational workflows have been tested.

## 7. Delivery sequence

### Phase 1 — Branded demonstrator
Apply Waimai branding, Auckland market defaults, NZD presentation, bilingual navigation, and realistic sample restaurant/menu data.

### Phase 2 — Persistent foundation
Implement the backend API contract and D1 data model. Replace demonstration-only in-memory order handling with durable order persistence.

### Phase 3 — Operational ordering
Add restaurant administration, order acceptance and status management, delivery/pickup rules, and customer order confirmation.

### Phase 4 — Launch readiness
Integrate a suitable payment provider, test refunds and failure cases, complete privacy/security checks, configure monitoring and backups, and validate end-to-end operations.

## 8. Upstream project and licensing

Waimai is based on the NextOrders Food project. Preserve applicable upstream copyright and MIT licence notices, and document Waimai-specific changes separately.
