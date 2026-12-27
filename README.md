# Product Options Manager

Product Options Manager is a Shopify app for configuring custom product options. Merchants can set up quantity tiers, size and material choices, and artwork upload fields. The app also supports CSV and spreadsheet imports and can sync supported price combinations to native Shopify variants.

## Live storefront

[KOAPACK](https://koapack.in/) is a production Shopify storefront where shoppers can see the product options interface in use:

- [Black Satin Drawstring Potli](https://koapack.in/products/black-satin-drawstring-potli) shows quantity tiers, size options, and a logo upload field.
- [Sunflower Tote](https://koapack.in/products/sunflowertote) shows quantity tiers, bag sizes, material choices, and a design upload field.

Both examples are from one store.

## Local development

You need a Shopify development store, access to a Shopify Dev Dashboard organization, PostgreSQL, and Node.js 20.19+ within the 20.x line or Node.js 22.12+.

1. Run `npm ci`.
2. Copy `.env.example` to `.env` and set `DATABASE_URL` to your development PostgreSQL instance.
3. Run `npm run config:link` and link a development app you control. Use the linked configuration for its client ID, development URL, redirects, and app proxy. Preserve the access scopes and `/apps/product-options` proxy in the example [app configuration](shopify.app.toml).
4. Run `npm run setup` to generate the Prisma client and apply migrations. Then run `npm run dev` and select your development store.

Run `npm test` for the app and storefront tests.

## Storefront integration

Copy the files in [`storefront/assets/`](storefront/assets/) and [`storefront/snippets/`](storefront/snippets/) into the matching directories of your Shopify theme. Render the snippet in a product template with `{% render 'product-options-manager', product: product %}` and verify the product form, pricing, and add-to-cart flow in a development theme. The integration assets expect the app proxy at `/apps/product-options`.

## License

Product Options Manager is available under the [MIT License](LICENSE). It builds on the Shopify React Router app template. See [Third-party notices](THIRD_PARTY_NOTICES.md) for Shopify's original copyright and license notice.
