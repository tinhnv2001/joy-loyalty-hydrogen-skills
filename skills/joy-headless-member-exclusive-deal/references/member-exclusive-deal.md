# `<JoyMemberExclusiveDeal/>` reference

For `@joy-loyalty/hydrogen` 0.5.x (needs `@joy-loyalty/sdk` 0.4.x) and `@joy-loyalty/weaverse-hydrogen` 0.3.x.

## Exports

| Package | Export |
|---|---|
| `@joy-loyalty/hydrogen` | `JoyMemberExclusiveDeal` (component), `JoyMemberExclusiveDealProps` (type), `JOY_POINTS_PRODUCT_FRAGMENT`, `JOY_POINTS_VARIANT_FRAGMENT` |
| `@joy-loyalty/weaverse-hydrogen` | `JoyMemberExclusiveDeal` (Weaverse block module, type `joy-member-exclusive-deal`; not in `joyComponents`) |
| `@joy-loyalty/sdk` | `JoyClient.getMemberExclusiveDeal({join?})` — used by the component; you don't call it |

## Props

| Prop | Type | Required | Notes |
|---|---|---|---|
| `apiUrl` | `string` | yes | Headless API base URL (`JOY_API_URL`). |
| `shopDomain` | `string` | yes | The shop's `*.myshopify.com` domain. |
| `initialData` | `JoyInitialDataResult \| null \| undefined` | yes | The root loader's `getJoyInitialData()` result. `null` / `undefined` → renders nothing, no warning. |
| `product` | `PointsStorefrontProduct \| null \| undefined` | yes | Product with `...JoyPointsProduct` (or the same fields inline). |
| `selectedVariant` | `PointsStorefrontVariant \| null \| undefined` | yes | Selected variant with `...JoyPointsVariant`. |
| `isLoggedIn` | `boolean` | no | `await customerAccount.isLoggedIn()`; pass for guests too (`false`). A shopper also counts as logged in when `initialData` has a customer. |
| `align` | `'left' \| 'center' \| 'right'` | no | Default left. Read at mount. |
| `loginUrl` | `string` | no | Guest Sign-in target. Falls back to `initialData.login_url`, then `/account/login`. |
| `onNavigate` | `(url: string) => void` | no | Client-side navigation for the Sign-in link (`useNavigate()`); else `window.location.assign`. |
| `tokenRoute` | `string` | no | Default `/api/joy-token`. Used for signed-in shoppers only; guests fetch without a token. |
| `assetUrl` | `string` | no | Widget-core CDN override (`JOY_WIDGET_ASSET_URL`). Unset in production. |
| `className` | `string` | no | Wrapper div class. |

There is no `context`, `cart`, `quantity` or styling prop.

## Fields the block reads

From `JOY_POINTS_PRODUCT_FRAGMENT` / `JOY_POINTS_VARIANT_FRAGMENT` (full GraphQL in the
`joy-headless-points-calculator` reference):

- `product.id` and `selectedVariant.id` (GIDs) — required; missing → `product snapshot missing`.
- `selectedVariant.price { amount currencyCode }` — required. The amount is the base of the Member
  price; `currencyCode` is the storefront currency.
- `product.collections(first: 20) { nodes { id } pageInfo { hasNextPage } }` — collection-scoped deals;
  `hasNextPage: true` hides deals that exclude collections.
- `product.priceRange.minVariantPrice` — optional (falls back to the variant price).

The block re-renders when `product.id`, `selectedVariant.id`, `selectedVariant.price.amount` or
`selectedVariant.price.currencyCode` changes.

## When the block renders nothing

No warning:

- `initialData` is `null` / `undefined`.
- No deal is visible for this shopper and product: inactive, not started or expired, tier not eligible
  (members), per-customer or total usage limit reached, not active today (date rules), product/variant
  or collection not covered.
- The customer left the program or is excluded from loyalty.

With one `[joy] JoyMemberExclusiveDeal: …` warning: see below.

## Console warnings

All start with `[joy] JoyMemberExclusiveDeal: `. Each message is logged at most once per mount.

| Message | Meaning |
|---|---|
| `widget core load failed` | The Joy widget core could not load (CSP, network, dead `JOY_WIDGET_ASSET_URL`). |
| `the widget core has no member-exclusive-deal surface (older CDN core), rendering nothing` | The CDN core predates this block. |
| `the member-exclusive-deal core has no mountMemberExclusiveDealCore, rendering nothing` | Incompatible core build. |
| `blob missing` | `initialData.blob` has no shop data (Joy storefront metafield not readable). |
| `member exclusive deal fetch failed: <code>` | The deal request failed. `PLAN_NOT_ELIGIBLE` → shop not on the Ultimate plan; `TOKEN_UNAVAILABLE` → `/api/joy-token` returned no token for a signed-in shopper; `NETWORK_ERROR` → `JOY_API_URL` unreachable or blocked by CSP `connect-src`. |
| `a logged-in shopper has no Joy customer yet, so the member exclusive deal is hidden. …` | Signed in, but the deal response has no Joy customer: token mint failed, the customer left the program, or the token belongs to another shop / was revoked. |
| `product snapshot missing` | `product` / `selectedVariant` missing, or missing `id` / `price.amount`. |
| `evaluating a member exclusive deal failed` | One malformed deal was skipped; the others still render. |
| `building the member exclusive deal view failed`, `render failed`, `mount failed` | Unexpected data; the block is hidden. Report to Joy support with the logged error. |
| `navigation failed` | `onNavigate` threw; the link falls back to a full page load. |
| `update failed`, `dispose failed` | Variant change or unmount error; harmless for the page. |

## What renders

- **Icon and style** from Joy admin → Member exclusive deal → Design (shared by all deals).
- **Intro** (store-level description + call to action from Design) — only while at least one visible
  deal is a legacy deal with no per-deal block text. Call to action for guests only. Rendered as HTML
  after sanitizing (scripts, `on*` handlers, `javascript:` links and iframes removed).
- **Per deal:** the deal name; its **Block text** description (`{{value}}` = the percentage, or the
  fixed amount in shop currency); its Action text as a Sign-in link (guests only, hidden when empty);
  **Member price** (see below); remaining spots with a progress bar (per-customer cap, or total usage
  limit); "Ends in …" for fixed end dates; quantity-rule rows; per-customer limit; minimum order
  amount / quantity lines. Block text (description, Action text, remaining spots) renders as plain
  text: HTML tags show literally, as on the theme block.

## Member price

Shown for the selected variant (a **Member price** label, the member price and the original price) when
**all** hold:

- The deal has per-deal block text, and its total usage limit is not used up.
- The storefront currency is known (`selectedVariant.price.currencyCode`).
- The deal is not POS-only and has no minimum quantity / minimum amount requirement.
- Either a **percentage** discount without a maximum discount cap, or a **fixed amount** that does not
  apply to all products and is not applied once per order.
- For a fixed amount, the storefront currency equals the shop currency (no conversion rate on headless).

Prices are formatted in the storefront currency.

## Currency

Deal amounts (fixed discounts, minimum order amount, quantity rules) are stored in the shop currency
and never converted. Storefront currency = shop currency → formatted normally. Different or unknown →
formatted with the shop's ISO code (e.g. `USD 50`).

## Endpoint (for debugging only)

`GET {JOY_API_URL}/member-exclusive-deal?d=<shop>.myshopify.com&l=<locale>` — optional auth.
Guest: no `Authorization`, response `Cache-Control: public, s-maxage=300`. Signed-in: `Authorization:
Bearer <token from /api/joy-token>`, response `private, no-store`. `403 PLAN_NOT_ELIGIBLE` when the
shop is not on the Ultimate plan.
