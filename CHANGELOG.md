# Changelog

All notable changes to `sharpapi/php-content-phone-detector` will be documented in this file.

## 1.1.0 - 2026-12-23

- Deprecated `detectPhones()`: the SharpAPI endpoint stops working on 2027-06-16. Calls now raise an `E_USER_DEPRECATED` notice.
- Allow Guzzle 8 (`guzzlehttp/guzzle` `^7.8.2|^8.0`), so the package installs in a new Laravel 13 app without downgrading Guzzle.
- Docs: added a Links section with the product page, related APIs and the company behind SharpAPI.

## 1.0.0 - 2026-01-09
- Initial release
