# DOM Quiz — Privacy Policy

**Last updated: 15 December 2026**

DOM Quiz is a quiz game. This page describes exactly what the app stores, where it is
stored, and how to have it deleted. It is written against what the code actually does,
not against what a template assumes.

## Who is responsible

DOM Quiz is an independent app made by one developer. For any question about your data,
or to ask for it to be deleted or exported, write to the contact address at the bottom
of this page.

## What the app stores about you

An account is a **username and a password**. Nothing more is required. We do not ask for
a phone number. This build has no Google, Apple, or other social sign-in.

| What | Why | When |
|---|---|---|
| Username | So other players can see who they are playing | Always |
| Email address | **Optional.** Only so a forgotten password can be reset | Only if you choose to give one |
| Password | To sign you in. Stored only as a hash, by Supabase Auth; never in readable form | Always |
| Terms / privacy acceptance (version + timestamp) | To record that you accepted before the account was created | At signup, guest start, or guest upgrade |
| Quiz results (topic, subcategory, language, questions answered, correct answers, date) | Your statistics screen | Each time you finish a quiz |
| Κόντρα match records (opponent, topics, score, answer times, Elo where it applies) | Live, async, and bot Κόντρα matches and rankings | Each related match |
| Presence (whether you are idle, searching or in a match, and when you were last seen) | Matchmaking, and ending matches that were abandoned | While you use online mode |
| Culture preference (`GR` / `WORLD`) | Question language and who you are matched with | When you choose a language in Settings |
| Friends and invite codes (other players only see usernames) | Social play | When you add a friend or open an invite |
| Achievements / medals and daily habit (streak, reminder preferences) | Progress and daily challenge | While you play |
| Skill progress (Junior / Mid / Senior per track) | “Learn something new” | When you finish levels |
| Reports about a question (reason + optional note) | So broken questions can be corrected | Only when you report one |
| Anonymous product events (app open, game start/finish, quiz drop-off, daily return) | Improve the product without ads or third-party SDKs | While analytics is enabled in Settings |
| Fair-play signals (delivery/answer timing; suspicion flags for review) | Reduce cheating in Κόντρα without auto-banning from a flag alone | During live / async / bot Κόντρα |
| In-app Κόντρα notifications (inside the app only) | Match results and challenges | When you play Κόντρα |

If you continue as a guest, an anonymous account is created with the nickname you choose.
It has **no email address** and is not linked to your identity in any way. If you later
turn it into a full account, it keeps the same records. **Online Κόντρα** needs a full
account.

**Elo** updates only for matches against a human (live or async Κόντρα). The official Bot
does **not** change Elo.

## What the app does not do

- **No advertising, and no advertising identifiers.**
- **No in-app purchases and no payments** in this build.
- **No third-party analytics or tracking SDKs.** Product analytics are our own, on
  Supabase, with no ad profiling and nothing that follows you between apps. You can turn
  them off under **Settings → General**.
- **No location, contacts, photos, microphone or camera.** The app never asks for them.
- **Nothing is sold or shared** with anyone for marketing.
- **We do not store a push notification token** (FCM/APNs). The daily reminder is a
  **local** device notification, and only if you turn it on.

## Crash reports

When the app hits an unexpected error it sends a crash report to Sentry so the bug can
be fixed. These reports are configured not to carry personal information: the option
that would attach user details is switched off, and the app's own log messages are
deliberately excluded from them, because those can mention a username. A report contains
the error, where in the code it happened, and the device model and operating system
version.

## Where your data is stored

- **Database and accounts:** Supabase, in the EU (Frankfurt, `eu-central-1`).
- **Crash reports:** Sentry, in the EU (Germany).
- **App distribution:** Apple (App Store / TestFlight) and Expo/EAS for builds; they do
  not see the contents of our player database.

Those providers act as data processors or distribution platforms for DOM Quiz.

## How long it is kept

Your account and its records are kept until you delete them. Presence and matchmaking
rows are short-lived and cleaned up automatically within minutes. Anonymous product
events are kept for product analysis; deleting your account clears any `user_id` link.
Anti-cheat flags follow the account (they are deleted with it). Crash reports are kept
for 90 days by Sentry's default retention.

## Deleting your account

Open the app, go to **Settings → Manage account → Delete account** (or **Profile → Edit
profile → Delete account**), and type your username to confirm.

This removes your profile, statistics, match history, presence, friends, medals, habit,
skill progress and password, immediately and permanently. Reports you filed about broken
questions are kept, because the question is still broken, but the record of who filed
them is erased. Product events remain with the `user_id` link cleared.

Deleting cannot be undone, and an online match in progress ends when the account goes.

Local reminders stop when you delete the account or uninstall the app.

## Exporting your data

From **Settings → Manage account → Export as JSON** you can download or share a copy of
your data (profile, stats, Elo, skills, habit, friends, reports, and so on). You can also
email the contact address below; we answer within 30 days.

## Your rights

If you are in the EU or the UK, you have the right to access your data, correct it, have
it deleted, and object to how it is handled. Deletion and export are built into the app,
as described above. For anything else, write to the contact address below and you will
get an answer within 30 days.

## Children

DOM Quiz is not directed at children under 13 and does not knowingly collect anything
from them. If you believe a child has made an account, write to the address below and it
will be removed.

## Changes to this policy

If this policy changes, the date at the top changes with it. A change that materially
affects how your data is handled will be announced in the app.

## Contact

Write to **manosvourtsanis7@gmail.com** with any question about your data, to ask for a copy of it, or to have it deleted.
