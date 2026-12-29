# Fashion Brand Platform — V1

A Next.js starter for a dark luxury / streetwear fashion store, with:
- Customer-facing storefront
- English / French / Arabic language switcher (Arabic RTL-ready text direction is intended for extension)
- TND price display
- Admin design editor at `/admin`
- Design controls for brand name, hero headline, description, image and colors
- Shopify Storefront API product listing endpoint
- Shopify cart creation that redirects to Shopify checkout

## Run locally
1. Install Node.js 20+.
2. Extract the project.
3. In this folder run `npm install`.
4. Copy `.env.example` to `.env.local`.
5. Add your Shopify store domain and Storefront API access token.
6. Run `npm run dev`.
7. Open `http://localhost:3000` and `http://localhost:3000/admin`.

Without Shopify credentials, the storefront displays sample products and demo buttons. Real checkout is disabled.

## Shopify connection
Create a Storefront API access token for your Shopify store and set:
- `SHOPIFY_STORE_DOMAIN`
- `SHOPIFY_STOREFRONT_ACCESS_TOKEN`
- `SHOPIFY_API_VERSION` to a currently supported API version

The app uses Storefront API to read products and create a cart checkout URL. Create actual products and variants in Shopify first. Make sure product prices/currency, inventory, shipping zones, taxes, and checkout/payment settings are configured in Shopify.

## Deploy for a public URL
1. Push this project to a private GitHub repository.
2. Import it into Vercel.
3. Add the same environment variables in Vercel Project Settings.
4. Deploy. Vercel will provide a public `*.vercel.app` URL.
5. Add a custom domain later if desired.

I cannot publish to your Vercel/Shopify accounts from this generated package. You must sign in and authorize deployment.

## Critical production checklist
- The `/admin` page is a prototype design editor, not secured. Do not publish it as-is with private business controls. Add authentication (e.g. Shopify customer/admin auth or a proper server-side admin auth provider) before production.
- Design settings currently save to browser localStorage only. They do not sync between devices/users. Add a database or CMS for shared persistent settings.
- Product and checkout API routes need testing against your actual Shopify store and supported Storefront API version.
- Shopify checkout/payment availability depends on your country, business eligibility, and provider support. Confirm an appropriate payment method for Tunisia before launch.
- Replace sample images and contact placeholders with licensed product photos and real business details.
- Add privacy, terms, shipping and returns pages before taking orders.
