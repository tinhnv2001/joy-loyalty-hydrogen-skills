---
name: joy-headless-member-exclusive-deal
description: >
  Add the Joy Loyalty "Member exclusive deal" block (<JoyMemberExclusiveDeal/>
  from @joy-loyalty/hydrogen 0.5.0+, or the Weaverse block from
  @joy-loyalty/weaverse-hydrogen 0.3.0+) to a Shopify Hydrogen product page:
  package upgrade, isLoggedIn in the root loader, Joy product/variant fields in
  the product query, mount next to the buy buttons, verification. Also use when
  debugging it (block not showing, member sees nothing, Member price missing,
  console warnings). Requires Joy headless to be installed already
  (joy-headless-install).
when-to-use: add Joy member exclusive deal to Hydrogen, Joy member deal on product page headless, JoyMemberExclusiveDeal, Joy exclusive deal Weaverse block, member price Hydrogen Joy, Joy member exclusive deal not showing, /joy-headless-member-exclusive-deal
argument-hint: "[path/to/product route or buy-buttons component]"
compatibility: Requires a Shopify Hydrogen storefront (React Router 7, @shopify/hydrogen >= 2025.5) where Joy headless is already installed (root loader returns getJoyInitialData(), /api/joy-token route), Customer Account API login, the Joy Ultimate plan, and @joy-loyalty/hydrogen >= 0.5.0 (@joy-loyalty/weaverse-hydrogen >= 0.3.0 for the Weaverse block)
metadata:
  author: tinhnv2001
  version: "1.0"
  short-description: "Add the Joy Member exclusive deal to a Hydrogen product page"
---

# Add the Joy Member exclusive deal to a Hydrogen product page

> **Goal:** mount `<JoyMemberExclusiveDeal/>` on the product page so shoppers see the Member exclusive
> deals that cover the product: guests get a teaser whose sign-in link is the deal's **Action text** (default "Join us now"), signed-in members get the
> deals they qualify for, and a **Member price** for the selected variant when the deal allows it.
> Deals, dates, limits, texts and design come from Joy admin → **Membership → Member exclusive deal**,
> the same settings as the Online Store theme block. Nothing is styled in code. These are automatic
> discounts: the block needs no cart wiring.

Merchant guide: https://help.joy.so/membership/member-exclusive-deal-headless/ ·
Developer docs: https://devdocs.joy.so/joy-headless-api/member-exclusive-deal/ ·
Full reference: `references/member-exclusive-deal.md` (props, fields, render rules, console warnings).

## 0. Prerequisites gate (check before touching code)

Stop and tell the user what is missing if any check fails.

- **Joy headless is installed.** The root loader returns `joy: await getJoyInitialData(...)` plus
  `joyApiUrl` and `joyShopDomain`, and `app/routes/api.joy-token.ts` (or `($locale).api.joy-token.ts`)
  exists. If not, run the `joy-headless-install` skill first. Do not half-install the auth here.
- **Ultimate plan.** The shop is on Joy's **Ultimate** (Enterprise) plan. Every Headless API call,
  including the deal fetch, answers `403 PLAN_NOT_ELIGIBLE` otherwise.
- **Customer Account API login works** (`context.customerAccount` is real, not stubbed). Without it
  every shopper is a guest and members never see their deals.
- **At least one active Member exclusive deal** exists in Joy admin, otherwise the block renders nothing.
- **Package versions.** `@joy-loyalty/hydrogen` **0.5.0** or later, which needs `@joy-loyalty/sdk`
  **0.4.0** or later; the Weaverse block needs `@joy-loyalty/weaverse-hydrogen` **0.3.0** or later.
  Check `npm view @joy-loyalty/hydrogen version` first: if 0.5.0 is not on npm yet, stop and tell the
  user the release is pending. Upgrade:
  `npm install @joy-loyalty/hydrogen@^0.5.0 @joy-loyalty/sdk@^0.4.0` (add
  `@joy-loyalty/weaverse-hydrogen@^0.3.0` on Weaverse; pnpm/yarn equivalent), then
  `rm -rf node_modules/.vite` before restarting dev.
- Never ask for, print or write `JOY_API_SECRET`. This skill does not need it; it stays server-only
  in `.env` / Oxygen env vars, never `PUBLIC_`.

## 1. Find where to mount

The product route: skeleton `app/routes/($locale).products.$handle.tsx`; Weaverse Pilot
`app/sections/main-product/*` (the buy buttons live in `app/sections/main-product/buy-buttons/index.tsx`).
Find the product query, the product loader data and the selected variant (Hydrogen's
`useOptimisticVariant(product.selectedOrFirstAvailableVariant, ...)` when the page has it).

Ask the user where the block goes. Default: right under the add-to-cart button, next to the Point
calculator if it is mounted there. The block is product page only.

Weaverse storefront: the user can also add the **Joy — Member exclusive deal** block in Studio
instead of mounting the component in code (§6). Ask which one; do not do both on one page.

## 2. Root loader — `isLoggedIn`

Return a top-level `isLoggedIn` for **every** visitor, next to the existing `joy` data (do not add a
second `getJoyInitialData` call):

```ts
const isLoggedIn = await context.customerAccount.isLoggedIn();
return {/* …existing root data, including joy, joyApiUrl, joyShopDomain… */ isLoggedIn};
```

- The Weaverse block reads exactly `root.isLoggedIn` (a boolean). Use that key name.
- If the Point calculator is installed, the root loader already computes `isLoggedIn` for `joyPoints`;
  reuse that value, do not call `isLoggedIn()` twice.
- Why it matters: a signed-in shopper whose Joy customer can't be loaded is **hidden** instead of being
  shown the guest teaser. Without the flag, that shopper is treated as a guest whenever the root `joy`
  data has no customer.

## 3. Product query — Joy fields

The block reuses the Point calculator fragments (exported from the package root). Spread them into the
**existing** product query:

```ts
import {JOY_POINTS_PRODUCT_FRAGMENT, JOY_POINTS_VARIANT_FRAGMENT} from '@joy-loyalty/hydrogen';
// product(handle: $handle) { ...JoyPointsProduct  selectedOrFirstAvailableVariant(...) { ...JoyPointsVariant } }
// append ${JOY_POINTS_PRODUCT_FRAGMENT} ${JOY_POINTS_VARIANT_FRAGMENT} to the query string
```

- **Point calculator already installed?** The fragments are already there. Do not append them twice
  (duplicate fragment definitions are a GraphQL error).
- **Query already selects the fields inline** (Weaverse Pilot's `PRODUCT_QUERY` does)? Check it has, on
  the product: `id`, `priceRange { minVariantPrice { amount currencyCode } }`,
  `collections(first: 20) { nodes { id } pageInfo { hasNextPage } }`; on the selected variant: `id`,
  `price { amount currencyCode }`. If so, add nothing.
- Keep `collections(first: 20)` at 20: it merges with the Redeem in Cart and Point calculator fields;
  another argument is a GraphQL field conflict.
- Keep the query's `@inContext(country: …)`: the variant's `price.currencyCode` is how the block knows
  the storefront currency.
- Validate the merged GraphQL (run the storefront and check the product query has no errors), then run
  the project's `codegen` and `typecheck` scripts.

## 4. Mount (plain Hydrogen or a Weaverse section you edit in code)

```tsx
import {JoyMemberExclusiveDeal, type JoyMemberExclusiveDealProps} from '@joy-loyalty/hydrogen';
import {useNavigate, useRouteLoaderData} from 'react-router';

const root = useRouteLoaderData('root') as any; // use the project's RootLoader type
const navigate = useNavigate();
const localePrefixedLoginUrl = '/account/login'; // prefix the locale on multi-locale stores (see below)
{root?.joyApiUrl && root.joyShopDomain ? (
  <JoyMemberExclusiveDeal
    apiUrl={root.joyApiUrl}
    shopDomain={root.joyShopDomain}
    initialData={root.joy ?? null}
    product={product as JoyMemberExclusiveDealProps['product']}
    selectedVariant={selectedVariant as JoyMemberExclusiveDealProps['selectedVariant']}
    isLoggedIn={root.isLoggedIn === true}
    loginUrl={localePrefixedLoginUrl}
    onNavigate={(url) => navigate(url)}
    {...(root.joyAssetUrl ? {assetUrl: root.joyAssetUrl} : {})}
  />
) : null}
```

- `selectedVariant`: pass the variant the page shows (the optimistic one if the page uses
  `useOptimisticVariant`). The block re-renders when the variant id or its price/currency changes.
- The casts are only for codegen types that TypeScript won't accept directly; drop them if it
  compiles without (Pilot casts the Point calculator props the same way, via `unknown`).
- `loginUrl`: the guest **Sign in** target. Locale-prefixed stores pass a prefixed path
  (`/fr-ca/account/login`; Pilot: `usePrefixPathWithLocale('/account/login')`). Without it: the Joy
  login URL from `initialData`, then `/account/login`.
- Optional: `align` (`'left'` default, `'center'`, `'right'`; read at mount), `className` (wrapper div),
  `tokenRoute` (only if the token route is not `/api/joy-token`).
- No cart props, no `context` prop, no `quantity`.

## 5. CSP

Nothing new if the storefront already merges `joyCspDirectives()` (or `JOY_CSP_DIRECTIVES`): the block
loads its code from the same Joy origin as `<JoyWidget/>` and fetches from `JOY_API_URL`. A CSP error
mentioning `joy.so` → merge every Joy directive, not only `connectSrc`.

## 6. Weaverse block (instead of §4)

Register the block explicitly. It is exported but **not** in `joyComponents`, because it only works on
product routes:

```ts
// app/weaverse/components.ts
import {joyComponents, JoyMemberExclusiveDeal} from '@joy-loyalty/weaverse-hydrogen';
export const components: HydrogenComponent[] = [/* existing */, ...joyComponents, JoyMemberExclusiveDeal];
```

- Studio name **Joy — Member exclusive deal** (type `joy-member-exclusive-deal`); one setting,
  **Alignment** (left / center / right, default left). Add it to the product template.
- It reads `product` and `product.selectedOrFirstAvailableVariant` (or `product.selectedVariant`) from
  the **product route loader**, and `joy` + `isLoggedIn` from the root loader. §2 and §3 are still
  required.
- It follows the loader's selected variant (`?variant=` or selected options). An optimistic variant
  selection shows once the loader revalidates. Mount the component (§4) if that lag matters.
- Its loader reads `JOY_API_URL`, `JOY_SHOP_DOMAIN`, `JOY_WIDGET_ASSET_URL` from the Weaverse env.
  Missing → Studio shows "Set the JOY_API_URL and JOY_SHOP_DOMAIN environment variables…".

## 7. What shoppers see (tell the user; nothing to configure in code)

- **Guest:** the deals that cover the product, with the deal's **Action text** as a Sign-in link to
  `loginUrl` (tier-only deals show as a teaser too). After signing in from that link, the first member
  request reports the click, so Joy's auto-tag for engaged members (when enabled) tags the customer,
  like the theme block.
- **Signed-in member:** the deals they qualify for (tier, dates, usage limits, products/collections,
  conditions), with no Sign-in link. A member who left the program, or a signed-in shopper Joy can't
  identify (token failure), sees nothing.
- **Per-deal text:** each deal's **Block text** (Description with `{{value}}`, Action text, Remaining
  spots text) is set on that deal in Joy admin → **Membership → Member exclusive deal**. Empty Action
  text hides the link. Design (colors, font, icon) is shared by every deal.
- **Shared intro:** the store-level description and call to action from the Design settings show only
  while a **legacy** deal (saved before per-deal block text existed) is visible.
- **Member price** for the selected variant, on deals with block text, when the deal is a percentage
  discount without a maximum discount cap, or a fixed amount that is not set to apply to all products
  or once per order; never for minimum-quantity/minimum-amount deals, POS-only deals, or a deal whose total
  usage limit is used up.
- **Currency:** deal amounts are in the **shop currency** and never converted. When the storefront
  currency differs (or is unknown), amounts show with the shop's ISO code (e.g. "USD 50") and a
  **fixed-amount Member price is hidden**; a percentage Member price still shows, in the storefront
  currency.
- **Per-deal Block text is plain text** (as on the theme block): HTML tags typed into it show
  literally. Only the legacy shared intro renders HTML, sanitized on headless (scripts, `on*`
  handlers, `javascript:` links and iframes are removed).

## 8. Verify (dev server, then the Oxygen preview)

- [ ] Guest (incognito), a product covered by an active deal → the deal shows with its **Action text** as a sign-in link.
- [ ] Click that link → the (locale-prefixed) login page.
- [ ] Signed in as a member → the deal copy shows without the Sign-in link and matches the same
      product on the Online Store theme (if the store has one).
- [ ] A percentage deal on a product → **Member price** shows for the selected variant; change the
      variant → the price and the deals update.
- [ ] A product no deal covers → nothing renders and no empty gap remains.
- [ ] Another storefront currency (if the store sells in several) → amounts show the shop's currency
      code; a fixed-amount Member price is hidden.
- [ ] Change a deal's Block text in Joy admin → shows after reload (guest responses are CDN-cached for
      up to 5 minutes).
- [ ] No `[joy] JoyMemberExclusiveDeal: …` warning, no `403` on `…/member-exclusive-deal` and no CSP
      error in the console / network tab.

Do not deploy. Hand the user the diff and the checklist; they deploy to an Oxygen preview first.

## 9. Troubleshooting

Every failure renders nothing and logs at most one `[joy] JoyMemberExclusiveDeal: …` warning per
message; it never throws into the page. Read the warning first (full list in the reference).

| Symptom / warning | Cause | Fix |
|---|---|---|
| Nothing renders, **no** warning | No active deal covers this product/variant for this shopper (dates, tier, limits, collections), or `initialData` is null, or `joyApiUrl`/`joyShopDomain` missing | Check the deal in Joy admin; check the root loader (§2, `joy-headless-install` §5) |
| `product snapshot missing` | Product or selected variant missing `id` / `price` | §3 fields, §4 props |
| `the widget core has no member-exclusive-deal surface (older CDN core), rendering nothing` | CDN widget core older than the package | Leave `JOY_WIDGET_ASSET_URL` unset in production; otherwise contact Joy support |
| `widget core load failed` | Core blocked by CSP or `JOY_WIDGET_ASSET_URL` points at a dead server | §5; unset `JOY_WIDGET_ASSET_URL` |
| `blob missing` | The Joy storefront metafield could not be read (`initialData.blob` empty) | Joy app installed and set up; `joy-headless-install` §1 |
| `member exclusive deal fetch failed: PLAN_NOT_ELIGIBLE` | Shop not on the Ultimate plan | Upgrade the Joy plan |
| `member exclusive deal fetch failed: TOKEN_UNAVAILABLE` | Signed-in shopper, `/api/joy-token` failed | `joy-headless-install` §13 (Headless secret, env vars) |
| `a logged-in shopper has no Joy customer yet, so the member exclusive deal is hidden…` | Token mint failed, the customer left the program, or the token belongs to another shop / was revoked | Check `/api/joy-token`; the rest is by design |
| Guest sees the teaser while signed in | `isLoggedIn` not passed and the root `joy` has no customer | §2 |
| A member sees a deal on the theme but not on headless | The deal's conditions use a customer field Joy does not send to headless (email, phone, city…) | Use country, state, customer tags or join date conditions |
| Exclude-collection deal missing on some products | Product in more than 20 collections | Known limit |
| Query errors after merging | Fragments appended twice, or `collections` with another argument | §3 |

## Known limits (tell the user, do not work around)

- **Product page only;** no cart or collection-page variant.
- **Shop currency only:** amounts are not converted; fixed-amount Member price is hidden in other currencies.
- **Products in more than 20 collections:** a deal that excludes collections is hidden for them.
- **Sanitized legacy intro:** scripts and click handlers in the shared intro (Design description /
  call to action) don't run on headless. Per-deal Block text is plain text everywhere.
- **No theme-editor preview mode;** where you mount decides placement.
