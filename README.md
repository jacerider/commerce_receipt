CONTENTS OF THIS FILE
---------------------

 * Introduction
 * Requirements
 * Installation
 * How it works
 * Notes


INTRODUCTION
------------

Provides a more flexible commerce order receipt.


REQUIREMENTS
------------

This module requires Drupal Commerce module.


INSTALLATION
------------

Install as you would normally install a contributed Drupal module. Visit
https://www.drupal.org/node/1897420 for further information.

OVERRIDES
------------

Overriding variables in the order receipt template can be done as follows:

```php
function front_preprocess_commerce_order_receipt(array &$variables) {
  $variables['order_label'] = t('Order/Quote');
  $variables['billing_label'] = t('Information');
  $variables['totals_status'] = FALSE;
  $variables['footer'] = t('<strong>Thank you for your order/quote!</strong><br>You will be contacted by a representative in 24 hours to confirm and review order/quote.');
}
```
