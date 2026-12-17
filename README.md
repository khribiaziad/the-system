# THE SYSTEM
An original offline-first personal RPG and financial tracker. Pure static HTML/CSS/JS, no backend or analytics. Financial records are kept in browser local storage; export JSON backups. GitHub Pages hosts only the generic code, not your records. Do not commit backups to this public repository.

## Install
Open the Pages URL in Safari, then Share > Add to Home Screen. Visit while online once for offline caching.

## Included
Quest creation and deadlines, XP and ranks, skills, reward shop, personal/business ledgers with internal transfers, monthly budgets, basic cash flow insights, CSV imports (date,account,type,amount,category,note), savings goals and allocation tracking, driving sessions and manual/foreground GPS distance, expenses and estimates, JSON backup.

## Limits
No guaranteed background GPS on iPhone, no automatic bank connection, no native notifications, no recurring quest or transaction engine, no formal accrual accounting or tax reports. Data is a local unencrypted browser record; device security and backups are necessary. Profit estimates use user-entered rates. Mixed session net includes all costs and is not a separate inDrive-only profit estimate. GPS is optional and never needs to be interacted with while moving.

## Frida and automatic quest engine
On first launch each local day, Frida assigns a configurable daily mission plan and a weekly milestone. The engine rotates storylines using recent quest history. You may swap or skip missions without a penalty, ask for short tasks or optional timed challenges, and request a flexible-income opportunity. Frida is a local rule-based interface, not the connected ChatGPT Dot; a summary export supports voluntary sharing with ChatGPT Frida. Missions are generated when opening the app (or at day rollover while open), not by background push notification.

## Quest timers
Start any open quest to use its suggested duration as a countdown. Pause, resume, stop and save elapsed time, or finish and claim XP. The timer uses a persisted starting timestamp, so it calculates elapsed time correctly after closing or reopening the app; no background JavaScript or notifications are required. Only one quest timer can run at a time. Overtime is allowed and does not auto-complete a mission.
