# HostingOxygen Cloud for MyBill

HostingOxygen cloud servers through the Products Reseller API: order, power, details, reinstall and console.

This is the official HostingOxygen Cloud infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- HostingOxygen Cloud website: https://panel.hostingoxygen.com

## Server types

HostingOxygen Cloud supports VPS through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **HostingOxygen Cloud** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the HostingOxygen Cloud credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Account Email | text | Yes |
| API Key | password | Yes |
| Existing Service IDs | text | No |

- **Account Email** — The email address you sign in to HostingOxygen with.
- **API Key** — Reseller Area → Settings. Stored encrypted.
- **Existing Service IDs** — Optional. HostingOxygen service IDs you already have, separated by commas. Servers MyBill orders are added automatically.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-hostingoxygen/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
