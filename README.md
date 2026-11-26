# PaySum links for Shopify

Add a PaySum payment link to a Shopify storefront without modifying Shopify Checkout.

1. In PaySum, copy the payment link you want to use.
2. In Shopify, open **Online Store → Themes → Customize**.
3. Add a **Custom Liquid** block, paste `paysum-payment-link.liquid`, and replace the blank `paysum_url` with your link.
4. Save, then test the button from the storefront.

The button opens PaySum in the same tab. It does not use the Shopify cart or create, sync, or fulfill Shopify orders. It is not a Shopify payment gateway.
