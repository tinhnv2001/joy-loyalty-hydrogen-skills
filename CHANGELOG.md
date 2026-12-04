# Changelog

## joy-headless-member-exclusive-deal 1.0 — 2026-12-04

- New skill: add the Member exclusive deal (`<JoyMemberExclusiveDeal/>`, `@joy-loyalty/hydrogen` 0.5.0+ with `@joy-loyalty/sdk` 0.4.0+; Weaverse block `JoyMemberExclusiveDeal` in `@joy-loyalty/weaverse-hydrogen` 0.3.0+) to a Hydrogen product page — prerequisites gate (Ultimate plan, release on npm), `isLoggedIn` in the root loader, Joy product/variant fields in the product query, mount or Weaverse registration, guest/member behaviour, per-deal text, Member price and shop-currency rules, verify checklist, console-warning troubleshooting and known limits.

## joy-headless-install 1.4 — 2026-12-04

- Points to `joy-headless-member-exclusive-deal` for the product-page deal block; notes the 0.5.0 requirement and the Weaverse `joy-member-exclusive-deal` block (registered manually).

## joy-headless-points-calculator 1.0 — 2026-11-16

- New skill: add the Point calculator (`<JoyPointsCalculator/>`, `@joy-loyalty/hydrogen` 0.4.0+) to a Hydrogen product page and cart — prerequisites gate, Customer Account query in the root loader (never throws), Joy product/variant/cart-line fragments, required cart-level discount fields by Storefront API version, mount for `context="product"` / `"cart"`, CSP, verify checklist, troubleshooting and known limits.

## joy-headless-install 1.3 — 2026-11-16

- Points to `joy-headless-points-calculator` for the product page / cart points estimate.

## joy-headless-redeem-cart 1.0.1 — 2026-11-06

- Fix: the block only sends `DiscountCodesUpdate` (no `LinesAdd`; Redeem in Cart has no free-product rewards).
- Fix: Storefront API version detection (`storefront.apiVersion` override, quarter mapping) and what to do below 2025-10.
- README: `npx skills update` does not install new skills; re-run `npx skills add`.

## joy-headless-redeem-cart 1.0 — 2026-11-06

- New skill: add the Redeem in Cart block (`<JoyRedeemCart/>`, `@joy-loyalty/hydrogen` 0.3.0+) to a Hydrogen cart drawer or cart page — prerequisites gate, mount with a dedicated cart fetcher, cart action that returns the cart, Default/Modern cart fragment by Storefront API version, client cart store sync, CSP, verify checklist and troubleshooting.

## joy-headless-install 1.2 — 2026-11-06

- Points to `joy-headless-redeem-cart` for the cart drawer block; notes the 0.3.0 requirement.

## joy-headless-install 1.1 — 2026-10-19

- Prerequisites hard-stop in §0: stop before touching code when the storefront, Joy app, Customer Account API or Headless secret is missing.
- Full frontmatter: `when-to-use`, `argument-hint`, `compatibility`, `metadata.version`.
- Never stub `customerAccount` (§5); session-cookie guard and `Vary: Accept-Encoding, Cookie` for full-page cache (§10); sign-up points verify step (§12) and symptom row (§13).

## joy-headless-install 1.0

- Initial skill.
