# Quidkeep

**A subscription tracker that shows you what you're paying for, and helps you cancel what you don't use.**

![Quidkeep: take control of your subscriptions](images/hero.svg)

🌐 [quidkeep.com](https://quidkeep.com)

## The problem

Subscriptions are easy to start and easy to forget. People lose track of what they've signed up for, and keep paying for things they don't use.

## What it does

- **Track subscriptions:** see them together in one place.
- **Edit them:** update the details when something changes.
- **Guided cancellation help:** get support when you want to cancel.
- **Chrome extension:** use Quidkeep from your browser, with the same account as the app.
- **Google sign-in:** sign in with an existing Google account.

<p align="center">
  <img src="images/extension-subscriptions.png" width="360" alt="The Quidkeep Chrome extension, showing three subscriptions and upcoming renewals">
  <br>
  <em>The Chrome extension</em>
</p>

## Tech stack

| Part | Built with |
| --- | --- |
| Mobile app | React Native, Expo SDK 54 |
| Browser extension | Chrome extension (Manifest V3) |
| Backend | Supabase: Postgres, Auth, Edge Functions |
| AI | Claude Sonnet, through a server-side proxy |

## Architecture

```mermaid
flowchart TB
    App["Mobile app"] --> Auth["Supabase Auth"]
    Ext["Chrome extension"] --> Auth
    Auth --> DB[("Postgres with row-level security")]
    Auth --> Edge["Edge Function"]
    Edge --> Claude["Claude API"]
```

This is a simplified view. The app and the extension share one sign-in system and one backend.

## Security and engineering decisions

- **Row-level security on all user data:** access rules are enforced in the database itself, so they don't depend on the app or the extension.
- **Server-side AI calls:** the AI key stays off users' devices, and usage is controlled by per-user rate limits and overall usage caps.
- **Hardened sign-in:** accounts are protected by stronger password checks, email verification codes and support for two-factor authentication.
- **Limited extension permissions:** the extension asks for ongoing access to a specific list of sites, not to every site.

## Status

Pre-launch: preparing the iOS app for App Store release. Find out more at [quidkeep.com](https://quidkeep.com).

## Source code

Source code is private. Happy to walk through it on a call.
