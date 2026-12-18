# Mage2Expert Zip Code Restriction – Hyvä Compatibility

Makes [Mage2Expert Zip Code Restriction](https://magentoexpert.co.in/extensions/zip-restriction.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: the allowed zip code list (exact codes, wildcards and
ranges), estimated delivery times, the order restriction, admin orders, import / export and the APIs. This
module replaces only the storefront zip code checker, which is a RequireJS / jQuery widget in the base module:

- **Product page** and **cart**: the zip code checker as a Tailwind form with a small vanilla JavaScript
  version of the widget. It calls the base module's check URL, so the answer, messages and estimated delivery
  time are the same as on Luma.
- **Inline** and **Popup** display (Zip Code Checker > Display Zip Code Checker As); the popup is a native
  `<dialog>` with the "Popup Design" content.
- The last checked zip code is remembered (same browser storage key as the base module) and checked again on
  the next page, and a `m2e-zip-checked` window event is dispatched after each check.
- On the product page the checker is shown under the price and Add to Cart button.

Checkout is not changed: Hyvä stores use the Luma checkout (or a Hyvä checkout) and the base module still blocks
orders to zip codes that are not allowed on the server.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Zip Code Restriction](https://magentoexpert.co.in/extensions/zip-restriction.html) (`mage2expert/module-zip-restriction`) 1.x
- Hyvä Theme 1.3 or later

## Installation

```bash
composer require mage2expert/hyva-compat-zip-restriction
bin/magento setup:upgrade
bin/magento cache:flush
```

Rebuild your Hyvä theme's styles afterwards (`npm run build` in `web/tailwind` of your theme).

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
