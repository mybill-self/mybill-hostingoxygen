# HostingOxygen Cloud integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `hostingoxygen`
- Class: `Modules\Providers\Hostingoxygen\HostingoxygenProvider`
- Installed path: `modules/providers/hostingoxygen/HostingoxygenProvider.php`

## Settings

- `email` (text), required — Account Email. The email address you sign in to HostingOxygen with.
- `api_key` (password), required — API Key. Reseller Area → Settings. Stored encrypted.
- `service_ids` (text) — Existing Service IDs. Optional. HostingOxygen service IDs you already have, separated by commas. Servers MyBill orders are added automatically.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
