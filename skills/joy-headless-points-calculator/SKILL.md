---
name: joy-headless-points-calculator
description: >
  Add the Joy Loyalty "Point calculator" block (<JoyPointsCalculator/> from
  @joy-loyalty/hydrogen 0.4.0+) to a Shopify Hydrogen product page and cart
  (page or drawer): package upgrade, Customer Account query in the root loader,
  Joy fragments in the product and cart queries, cart-level discount fields,
  mount with context="product" / "cart", verification. Also use when debugging
  it (block not showing, cart estimate missing, VIP/tag rules not applied).
  Requires Joy headless to be installed already (joy-headless-install).
when-to-use: add Joy point calculator to Hydrogen, Joy earn X points on product page headless, JoyPointsCalculator, points estimate in Hydrogen cart, Joy points calculator not showing, /joy-headless-points-calculator
argument-hint: "[path/to/product route or cart component]"
compatibility: Requires a Shopify Hydrogen storefront (React Router 7, @shopify/hydrogen >= 2025.5) where Joy headless is already installed (root loader returns getJoyInitialData(), /api/joy-token route), Customer Account API login, and @joy-loyalty/hydrogen >= 0.4.0
metadata:
  author: tinhnv2001
  version: "1.0"
  short-description: "Add the Joy Point calculator to a Hydrogen product page and cart"
---

# Add the Joy Point calculator to a Hydrogen storefront

> **Goal:** mount `<JoyPointsCalculator/>` so shoppers see "Earn X points" for the selected variant
> and quantity on the product page, and the points the whole cart earns in the cart page or drawer.
> The estimate is computed by Joy from the same programs, VIP tier rates and earning limits as the
> Online Store theme block, so the numbers match. Design and texts come from Joy admin →
> **Branding → Point calculator**. Nothing is styled in code.

Merchant guide: https://help.joy.so/on-site-content/product-page/point-calculator-headless/ ·
Developer docs: https://devdocs.joy.so/joy-headless-api/points-calculator/ ·
Full reference: `references/points-calculator.md` (props, fragments, hide rules).

## 0. Prerequisites gate (check before touching code)

Stop and tell the user what is missing if any check fails.

- **Joy headless is installed.** The root loader returns `joy: await getJoyInitialData(...)` plus
  `joyApiUrl` and `joyShopDomain`, and `app/routes/api.joy-token.ts` (or `($locale).api.joy-token.ts`)
  exists. If not, run the `joy-headless-install` skill first. Do not half-install the auth here.
- **Customer Account API login works** (`context.customerAccount` is real, not stubbed). Without it
  every shopper is a guest and VIP rates never apply.
- **Package version.** `@joy-loyalty/hydrogen` must be **0.4.0 or later** (with `@joy-loyalty/sdk`
  0.3.1+). Older → upgrade: `npm install @joy-loyalty/hydrogen@^0.4.0 @joy-loyalty/sdk@^0.3.1`
  (pnpm/yarn equivalent), then `rm -rf node_modules/.vite` before restarting dev.
- Never ask for, print or write `JOY_API_SECRET`. This skill does not need it.

## 1. Find where to mount

- **Product page:** the product route (skeleton: `app/routes/($locale).products.$handle.tsx`;
  Weaverse Pilot: `app/sections/main-product/*`). Find the product query, the selected variant and
  the quantity state. If the page has no quantity state, pass nothing (default 1).
- **Cart:** the component that renders a non-empty cart (skeleton: `app/components/CartMain.tsx` →
  `CartSummary`; Pilot: `app/components/cart/cart-summary.tsx`). One component covers both drawer and page.

Ask the user: product page, cart, or both? Default: both, product block under the add-to-cart button,
cart block above the checkout button.

## 2. Root loader — customer input

Customer tags and the B2B flag live in Shopify, so the root loader supplies them. Next to the existing
`getJoyInitialData` call (do not add a second one):

```ts
import {JOY_POINTS_CUSTOMER_ACCOUNT_QUERY, toJoyPointsCustomerInput} from '@joy-loyalty/hydrogen';

const isLoggedIn = await context.customerAccount.isLoggedIn();
// `.catch(() => null)`: this optional query must never throw into the root loader.
const [joy, account] = await Promise.all([
  getJoyInitialData({/* … the existing options, unchanged … */}),
  isLoggedIn ? context.customerAccount.query(JOY_POINTS_CUSTOMER_ACCOUNT_QUERY).catch(() => null) : null,
]);
const {customerTags, isB2B} = isLoggedIn
  ? toJoyPointsCustomerInput(account?.data?.customer)
  : {customerTags: undefined, isB2B: undefined};

return {/* …existing root data, including joy… */ joyPoints: {customerTags, isB2B, isLoggedIn}};
```

- Pass `isLoggedIn` for **every** visitor. Never pass `customerTags` / `isB2B` for a guest.
- `joyPoints` is personalized root data: the same full-page cache rules as the rest of the logged-in
  root data (`joy-headless-install` §10). Do not make the root loader cacheable to fit this in.

## 3. Product query — fragments

Spread the fragments into the **existing** product query (exported from the package root):

```ts
import {JOY_POINTS_PRODUCT_FRAGMENT, JOY_POINTS_VARIANT_FRAGMENT} from '@joy-loyalty/hydrogen';
// product { ...JoyPointsProduct  selectedOrFirstAvailableVariant(...) { ...JoyPointsVariant } }
// append ${JOY_POINTS_PRODUCT_FRAGMENT} ${JOY_POINTS_VARIANT_FRAGMENT} to the query string
```

- Selling subscriptions? Also `...JoyPointsVariantSellingPlans` (`JOY_POINTS_VARIANT_SELLING_PLANS_FRAGMENT`)
  and pass `sellingPlanId` (the selected plan GID). Needs the `unauthenticated_read_selling_plans`
  Storefront scope; without it subscription purchases are estimated as one-time.
- Keep `collections(first: 20)` at 20 — it merges with the Redeem in Cart fragment; another argument
  is a GraphQL field conflict.

## 4. Cart query — line fragment + cart-level discounts

1. Spread `...JoyPointsCartLine` (`JOY_POINTS_CART_LINE_FRAGMENT`) **inside** the existing
   `lines(first: $numCartLines) { nodes { … } }` of `CART_QUERY_FRAGMENT` (skeleton: `app/lib/fragments.ts`).
   Never add a second `lines` selection. Optional: `...JoyPointsCartLineSellingPlan`.
2. **Required for `context="cart"`:** on the `Cart`, select `discountCodes { code applicable }` and the
   order-level allocations. Find the Storefront API version the same way as `joy-headless-redeem-cart` §5:
   - 2025-10 → 2026-10 (default): `discountAllocations { targetType discountedAmount { amount currencyCode } ... on CartCodeDiscountAllocation { code } }` on the `Cart`.
   - 2026-07 and later (modern): `joyAllDiscounts: discountAllocations(lineLevelOnly: false) { … same selection … }` on each `CartLine`.
   If the Redeem in Cart fragment is already merged, these fields are already there — check, don't duplicate.
   Without one of the two sources the cart block **hides** (one console warning), even with no code:
   automatic order discounts are only visible through them.
3. Validate the merged GraphQL against the project's API version (or run the storefront and check the
   queries have no errors), then run the project's `codegen` and `typecheck` scripts.

## 5. Mount

Product page:

```tsx
import {JoyPointsCalculator} from '@joy-loyalty/hydrogen';
import {useRouteLoaderData} from 'react-router';

const root = useRouteLoaderData('root') as any; // use the project's RootLoader type
{root?.joyApiUrl && root.joyShopDomain ? (
  <JoyPointsCalculator
    apiUrl={root.joyApiUrl}
    shopDomain={root.joyShopDomain}
    initialData={root.joy ?? null}
    context="product"
    product={product}
    selectedVariant={selectedVariant}
    quantity={quantity}
    customerTags={root.joyPoints?.customerTags}
    isB2B={root.joyPoints?.isB2B}
    isLoggedIn={root.joyPoints?.isLoggedIn}
    {...(root.joyAssetUrl ? {assetUrl: root.joyAssetUrl} : {})}
  />
) : null}
```

Cart (drawer and page): same props with `context="cart"` and `cart={cart}` instead of
`product` / `selectedVariant` / `quantity`.

- `context` is explicit: `"product"` or `"cart"`. Anything else renders nothing.
- Client-side navigation: pass `onNavigate={useNavigate()}`; otherwise join/login links do a full load.
- Locale-prefixed stores: pass a prefixed `loginUrl` (`/fr-ca/account/login`). The merchant's
  **Text action link** still wins when set.
- The guest join link opens the widget via `#joy-open` when Joy admin is set to **Open loyalty widget**;
  `<JoyWidget/>` must be mounted for that.

## 6. CSP

Nothing new if the storefront already merges `joyCspDirectives()` (or `JOY_CSP_DIRECTIVES`): the block
loads its code from the same Joy origin as `<JoyWidget/>`. A CSP error mentioning `joy.so` → merge
every Joy directive, not only `connectSrc`.

## 7. Verify (dev server, then the Oxygen preview)

- [ ] Guest (incognito), product page → "Earn X points" under the add-to-cart button.
- [ ] Change variant and quantity → the number updates.
- [ ] Cart drawer with a product → the cart estimate shows. Apply a discount code → it updates.
- [ ] Signed in as a VIP member → the estimate matches the same product on the Online Store theme
      (if the store has one) or the tier's earning rate in Joy admin.
- [ ] Guest join link → opens the widget or the login page, as set in Joy admin.
- [ ] Change the icon or text color in Joy admin **Branding → Point calculator** → reflected after reload.
- [ ] No `[joy] JoyPointsCalculator: …` warning and no CSP error in the console.

Do not deploy. Hand the user the diff and the checklist; they deploy to an Oxygen preview first.

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Cart block never shows, one warning | No cart-level discount source in the cart query | §4 step 2 |
| Nothing renders, one warning | `context` missing/invalid, `initialData` null, or widget core outdated/blocked | §5; leave `JOY_WIDGET_ASSET_URL` unset in production; §6 |
| Block hidden for a signed-in customer | Their Joy balance didn't load (`deferCustomerBalance: true`, failed `/customer`, token 401), they left the program / are segment-excluded, B2B excluded, or reached the earning limit | Check `/api/joy-token` (→ `joy-headless-install` §13); the rest is by design |
| VIP/tag rules don't apply, B2B not hidden | `customerTags` / `isB2B` not passed | §2 |
| Subscriptions estimated as one-time | Selling-plan fragments or `sellingPlanId` missing | §3 |
| Block hidden in another currency | Base currency only (v1) | Test in the shop's base currency |
| Query errors after merging | Modern variant on API ≤ 2026-04, duplicated `lines`, or `collections` with another argument | §3, §4 |

## Known limits (tell the user, do not work around)

- **Base currency only:** a cart or buyer currency other than the shop's base currency → the block renders nothing.
- **Cart total only:** no per-line estimate.
- **V4 look, no counting animation;** HTML in the calculator texts shows as plain text.
- **Free gifts:** a cart with a Joy free-gift line can read about one minor unit per gift line higher than the theme block.
- **Products in more than 20 collections** can differ from the theme block.
- **No Weaverse block yet:** use the component directly.
- **Choose positions / Also use on Cart Page** in Joy admin apply to Online Store themes only; where you mount decides placement.
