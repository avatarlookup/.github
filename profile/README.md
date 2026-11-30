# AvatarLookup

Public avatar lookups and portrait attribute analysis.

[**Website**](https://avatarlookup.com) · [**API documentation**](https://avatarlookup.com/api-docs) · [**Pricing**](https://avatarlookup.com/pricing) · [**Get an API key**](https://avatarlookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=avatarlookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Repository | Product code | How it runs | Input |
|---|---|---|---|
| **[Image profile analysis](https://github.com/avatarlookup/image-profile-analysis-api)** | `image_profile` | Realtime image upload | image file |
| **[Email avatar analysis](https://github.com/avatarlookup/email-avatar-profile-api)** | `email_profile` | Realtime (single or multi) | email address |
| **[WhatsApp avatar analysis](https://github.com/avatarlookup/whatsapp-avatar-profile-api)** | `ws_profile` | Realtime (single or multi) | phone number (E.164) |
| **[WhatsApp avatar analysis (bulk)](https://github.com/avatarlookup/whatsapp-bulk-avatar-api)** | `ws_profile_batch` | Bulk file task | phone number (E.164) |
| **[Telegram number profile (bulk)](https://github.com/avatarlookup/telegram-bulk-number-profile-api)** | `tg_profile_batch` | Bulk file task | phone number (E.164) |
| **[Viber number profile (bulk)](https://github.com/avatarlookup/viber-bulk-profile-api)** | `viber_profile_batch` | Bulk file task | phone number (E.164) |
| **[LINE avatar analysis (bulk)](https://github.com/avatarlookup/line-bulk-profile-api)** | `line_profile_batch` | Bulk file task | phone number (E.164) |
| **[Zalo number profile (bulk)](https://github.com/avatarlookup/zalo-bulk-profile-api)** | `zalo_profile_batch` | Bulk file task | phone number (E.164) |
| [avatarlookup-resources](https://github.com/avatarlookup/avatarlookup-resources) | — | — | Technical notes, guides and announcements |

## Which call to use

All endpoints share one API key (`X-API-Key`), one balance and the base URL `https://api.avatarlookup.com`.

- **Realtime:** `POST /api/v1/check` for one identifier, or `POST /api/v1/batch-check` for up to 100. The answer comes back in the same response — use it in sign-up forms, CRMs and support tools.
- **Bulk:** `POST /api/v1/bulk-tasks` uploads a `.txt`/`.csv` file and returns a task id; poll `GET /api/v1/bulk-tasks/{id}` and download `result_url` when it succeeds.

Prices are on the [pricing page](https://avatarlookup.com/pricing); the repositories do not hard-code them.

*Last reviewed: 2026-11-30.*
