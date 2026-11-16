# `<JoyPointsCalculator/>` reference

For `@joy-loyalty/hydrogen` 0.4.x. All fragments below are exported from the package root —
import the constants instead of copying the GraphQL; they are shown here so you can check a merge.

## Props

| Prop | Type | Required | Notes |
|---|---|---|---|
| `apiUrl` | `string` | yes | Headless API base URL (`JOY_API_URL`). Used for **Join Program**. |
| `shopDomain` | `string` | yes | The shop's `*.myshopify.com` domain. |
| `initialData` | `JoyInitialDataResult \| null` | yes | The root loader's `getJoyInitialData()` result. `null` → renders nothing. |
| `context` | `'product' \| 'cart'` | yes | Where the block lives. Explicit, never inferred. |
| `product` | `PointsStorefrontProduct \| null` | product | Product with `...JoyPointsProduct`. |
| `selectedVariant` | `PointsStorefrontVariant \| null` | product | Selected variant with `...JoyPointsVariant`. |
| `quantity` | `number` | no | Quantity picked on the page; default 1. |
| `sellingPlanId` | `string \| null` | no | Selected selling plan GID; none → one-time purchase. |
| `cart` | cart \| `() => cart` | cart | Cart with `...JoyPointsCartLine`; falls back to `<JoyProvider cart>`. |
| `customerTags` | `string[]` | no | `toJoyPointsCustomerInput(...).customerTags`; logged-in only. |
| `isB2B` | `boolean` | no | `toJoyPointsCustomerInput(...).isB2B`; logged-in only. |
| `isLoggedIn` | `boolean` | no | `await customerAccount.isLoggedIn()`; pass for guests too (`false`). |
| `align` | `'left' \| 'center' \| 'right'` | no | Default left (as the theme block). Read at mount. |
| `loginUrl` | `string` | no | Fallback join/login target. Merchant's **Text action link** wins, then this, then `initialData.login_url`, then `/account/login`. |
| `tokenRoute` | `string` | no | Default `/api/joy-token`. |
| `onNavigate` | `(url) => void` | no | `useNavigate()`; else a full page load. |
| `onJoinClick` | `(action) => boolean \| void` | no | Called before a join click is handled; return `true` to take over. |
| `assetUrl` | `string` | no | Widget-core CDN override (`JOY_WIDGET_ASSET_URL`). Unset in production. |
| `className` | `string` | no | Wrapper div class. |

## When the block renders nothing

- `context` not `"product"` / `"cart"`, or `initialData` is `null` (one warning).
- Widget core without `loadPointsCalculatorCore` (one warning).
- `context="cart"` with neither `Cart.discountAllocations` nor `joyAllDiscounts` on the lines (one warning).
- Cart or buyer currency ≠ shop base currency.
- B2B customer on a shop that excludes B2B customers (needs `isB2B`).
- Customer tagged as having left the program (needs `customerTags`), left the program, or excluded by a membership segment.
- Logged-in shopper whose Joy state is unknown: `deferCustomerBalance: true`, failed `/customer`, or failed token mint when `isLoggedIn` is passed (one warning). Never shown with guest numbers.
- Logged-in member who reached the earning limit.
- Nothing to earn (0 points and no store credit).

A signed-in member's estimate is capped to `earningLimit.remainingCapacity` from `GET /customer`, and
the tier rate uses `assignedTierId` (falls back to `tier.id` on an older backend).

## Join button

- Guest: with Joy admin **Trigger: Point Calculator link (non-login customers)** = **Open loyalty widget**,
  it opens the widget via `#joy-open` (needs `<JoyWidget/>` mounted; otherwise it navigates to the login URL).
  With **Redirect to login page**, it navigates to the login URL.
- Logged-in shopper who hasn't joined: **Join Program** → `POST /customer/join-program`
  (`joinFrom: product_page`), reload on success.
- `onJoinClick` returning `true` overrides both.

## Fragments (Storefront API, validated on 2026-04, 2026-07, 2026-10)

### `JOY_POINTS_PRODUCT_FRAGMENT`

```graphql
fragment JoyPointsProduct on Product {
  id
  title
  tags
  vendor
  productType
  priceRange {
    minVariantPrice {
      amount
      currencyCode
    }
  }
  collections(first: 20) {
    nodes {
      id
      title
    }
    pageInfo {
      hasNextPage
    }
  }
}
```

### `JOY_POINTS_VARIANT_FRAGMENT`

```graphql
fragment JoyPointsVariant on ProductVariant {
  id
  price {
    amount
    currencyCode
  }
  compareAtPrice {
    amount
    currencyCode
  }
}
```

### `JOY_POINTS_VARIANT_SELLING_PLANS_FRAGMENT`

```graphql
fragment JoyPointsVariantSellingPlans on ProductVariant {
  sellingPlanAllocations(first: 10) {
    nodes {
      sellingPlan {
        id
      }
      checkoutChargeAmount {
        amount
        currencyCode
      }
      priceAdjustments {
        price {
          amount
          currencyCode
        }
      }
    }
  }
}
```

### `JOY_POINTS_CART_LINE_FRAGMENT`

```graphql
fragment JoyPointsCartLine on CartLine {
  id
  quantity
  cost {
    totalAmount {
      amount
      currencyCode
    }
    subtotalAmount {
      amount
      currencyCode
    }
    compareAtAmountPerQuantity {
      amount
      currencyCode
    }
  }
  discountAllocations {
    targetType
    discountedAmount {
      amount
      currencyCode
    }
    ... on CartCodeDiscountAllocation {
      code
    }
  }
  merchandise {
    ... on ProductVariant {
      id
      price {
        amount
        currencyCode
      }
      compareAtPrice {
        amount
        currencyCode
      }
      product {
        id
        title
        tags
        vendor
        productType
        priceRange {
          minVariantPrice {
            amount
            currencyCode
          }
        }
        collections(first: 20) {
          nodes {
            id
            title
          }
          pageInfo {
            hasNextPage
          }
        }
      }
    }
  }
}
```

### `JOY_POINTS_CART_LINE_SELLING_PLAN_FRAGMENT`

```graphql
fragment JoyPointsCartLineSellingPlan on CartLine {
  sellingPlanAllocation {
    sellingPlan {
      id
    }
  }
}
```

### `JOY_POINTS_CUSTOMER_FRAGMENT`

```graphql
fragment JoyPointsCustomer on Customer {
  tags
  companyContacts(first: 1) {
    nodes {
      id
    }
  }
}
```

### `JOY_POINTS_CUSTOMER_ACCOUNT_QUERY`

```graphql
query JoyPointsCustomer {
  customer {
    ...JoyPointsCustomer
  }
}
```

`JOY_POINTS_CUSTOMER_ACCOUNT_QUERY` is a **Customer Account API** query (run it with
`context.customerAccount.query`, not `storefront.query`) and already includes `JoyPointsCustomer`.

## Cart-level discount fields (required for `context="cart"`)

Default (Storefront API 2025-10 → 2026-10), on the `Cart`:

```graphql
discountCodes { code applicable }
discountAllocations { targetType discountedAmount { amount currencyCode } ... on CartCodeDiscountAllocation { code } }
```

Modern (2026-07 and later), `discountCodes` on the `Cart` plus, on each `CartLine`:

```graphql
joyAllDiscounts: discountAllocations(lineLevelOnly: false) { targetType discountedAmount { amount currencyCode } ... on CartCodeDiscountAllocation { code } }
```

These are the same fields the Redeem in Cart fragment selects; merge, don't duplicate.
