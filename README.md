# Infrangible Catalog Product Option Cart Hyvä

Shows the selected custom options with their own prices in the cart of stores with a Hyvä theme, like
[Catalog Product Option Cart](https://www.infrangible.dev/modules/catalog-product-option-cart) in Luma.

## Features

- The options of each item with their prices, below the item.
- The price of the item is shown without the options.
- Prices with tax, without tax or both, as set for the cart.

## How it works

The prices are calculated in the base module. This module replaces its template for the cart, and adds the styles. It needs
no JavaScript and works with the CSP version of the theme, too.

## Configuration

There are no settings.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-product-option-cart` 2.0

## Installation

```bash
composer require infrangible/m2-catalog-product-option-cart-hyva
bin/magento module:enable Infrangible_CatalogProductOptionCartHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Product Option Cart Hyvä is licensed under the MIT License - see the LICENSE file for details.
