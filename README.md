# Commute

A read-only offline iOS app that caches your Reddit subscriptions every morning for offline reading during your commute.

## What it does

Commute syncs your Reddit subscriptions once daily (default 7am) and stores posts and comments locally on your device. Once synced, everything is readable with zero internet connection — perfect for subway, train, or any commute with spotty connectivity.

## Key features

- **Offline-first** — full posts and comments cached to local SQLite database
- **Reddit OAuth** — users log in with their own Reddit account, no shared credentials
- **Read-only** — no posting, voting, commenting, or any write actions
- **Anti-doomscroll** — fixed daily briefing, no infinite scroll or pull-to-refresh
- **Automatic sync** — background task runs once at a user-chosen time each morning
- **Image caching** — preview images stored locally for offline viewing
- **Privacy-first** — no analytics, no ads, no data sent to external servers

## Technical details

- **Platform:** Native iOS (Swift / SwiftUI)
- **Minimum iOS:** 16.0
- **Local storage:** SQLite via raw SQLite3 (no external dependencies)
- **Background sync:** iOS BGAppRefreshTask
- **Authentication:** Reddit OAuth 2.0 (installed app flow)
- **API usage:** Read-only — fetches subreddit listings and comments once daily per user

## API usage pattern

Each user authenticates with their own Reddit OAuth token. All API calls are made using that individual user's token — not a shared account. The app fetches:

- `/r/{subreddit}/hot.json` — once per subreddit per day
- `/r/{subreddit}/comments/{id}.json` — once per post per day

No continuous polling. No background requests beyond the single daily sync.

## Privacy

- No user data collected or transmitted
- No third-party analytics
- No advertising
- All content stored locally on user's device only

## Status

Currently in development. Awaiting Reddit API approval.

## Contact

- Twitter/X: [@5am_indie](https://x.com/5am_indie)
- Email: prav10194@gmail.com
