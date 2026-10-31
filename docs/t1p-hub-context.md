# T1P AI & Automation Hub: context for the build

**Source:** "T1P AI & Automation Hub: BOSGAME P3 Plus Setup Plan" (Oct 31, 2026), owner Jason James.
**Load this** in any session that builds, runs, or troubleshoots the hub (Claude Desktop, Claude Code, or cloud sessions that reference the hub).

## Purpose

One always-on box (`T1P-HUB`, BOSGAME P3 Plus, Ryzen 7 7840HS, 16GB, 1TB, Windows 11 Pro) at the Lake Oswego office. It is the only machine paired to Claude. It runs tasks that need a local file, a logged-in browser, PowerPoint, or heavy rendering.

**Rule:** cloud-capable work stays in the cloud. A reboot of the hub must never stop the business.
**Rule:** if a task touches the hub, its output lands in Google Drive or a published link so it can be read on a phone.

## Hub vs. cloud split

| Hub | Cloud (no hub needed) |
|---|---|
| Render Studio reels (Thursday batch, ffmpeg AMF) | Cowork scheduled tasks: sub pay Mon/Tue, email triage, lead audits |
| Deck Engine Mon/Wed/Fri (HCP key, PowerPoint) | GHL Command Center + Marketing Dashboard (Netlify) |
| T1P Daily Social Run + ACQ (logged-in Chrome) | Make.com scenarios, GHL workflows |
| CompanyCam reconciliation, photo-geo-organizer | Windsor.ai pulls, Gmail/Drive/Calendar connectors |
| HCP data warehouse nightly pulls (DuckDB) | ChatGPT and Claude chat on any device |

## Folder layout (`C:\T1P`)

- `engines\`: code tools (render-studio, deck-engine, social-run, warehouse)
- `inbox\`: files sent from the phone land here
- `logs\`: each engine's `RUN_LOG.md` and `LESSONS.md`
- `CLAUDE.md`: the single router file (phrase to engine mapping, build commands, output locations)
- `.env`: API keys. Never inside a Drive-synced folder. Windows Credential Manager is also acceptable.

## Install order (one Windows user account for everything)

1. Chrome + Claude in Chrome extension. One profile per identity: T1P main, Juan/social, ACQ.
2. Claude Desktop (Cowork bridge, Dispatch, computer use, Code tab).
3. Claude Code (pick one surface; see Insights).
4. Google Drive for Desktop, **streaming mode** (never mirror).
5. Microsoft 365 (PowerPoint, Excel).
6. Toolchain: Git, Node LTS, Python 3.12, ffmpeg (confirm `h264_amf` in `ffmpeg -encoders`), DuckDB.
7. Chrome Remote Desktop (break-glass only).
8. ChatGPT desktop (see Insights; optional).

## Always-on hardening

- Autologon (Sysinternals) so the session survives Windows Update restarts.
- Startup: Claude Desktop, Chrome profiles, Drive for Desktop.
- Watchdog: Task Scheduler every 5 minutes relaunches Claude Desktop or Chrome if closed.
- Heartbeat: every 15 minutes the hub writes a timestamp file to Drive. A cloud task checks it at 7 AM and alerts if more than 30 minutes stale.
- Update window: active hours 5 AM to 11 PM; restarts only Saturday 3 AM. Never during Thursday renders or deck builds.
- BIOS: Restore on AC Power Loss ON, Wake on LAN ON, SVM ON.
- Power: sleep and hibernate Never on AC; USB selective suspend OFF.
- BitLocker on; recovery key saved to Microsoft account. Defender on.
- Weekly job deletes render scratch files older than 14 days after confirmation in the Drive reels folder.

## Engine migration order

1. Render Studio (Thursday batch overnight; output to the "Social Media Reels - Claude T1P" Drive folder; Juan schedules in GHL for 6 PM).
2. Instagram planning tool to Render Studio handoff.
3. Deck Engine (Mon/Wed/Fri; same build commands and artifact links).
4. T1P Daily Social Run + Juan follow-up (Run folder: SocialMedia_Campaign/t1p-social-run).
5. ACQ strategy brain (see `anthropic-skills:acq-strategy-brain`).
6. CompanyCam reconciliation + photo-geo-organizer (nightly).
7. HCP data warehouse (new build; nightly pulls to DuckDB, pushed to Marketing Dashboard).

Every engine: read `LESSONS.md` before running, append to `RUN_LOG.md` after, send a short recap to the phone.

## Phone control

- **Layer 1:** Claude app. Plain-language commands ("build friday", "render this week's reels"). Requires Remote Control on the hub with **`C:\T1P` as the served folder**, so the router and all engines are reachable.
- **Layer 2:** results via links or Drive, never only local files.
- **Layer 3:** Chrome Remote Desktop for logins, CAPTCHAs, and 2FA that block a run. Jason taps through, then hands back.

## Rollout timeline

- **Week 1 (Nov 1–7):** box live, hardening, phone link test, unplug test (must recover unattended).
- **Week 2 (Nov 8–14):** Render Studio (Thu Nov 12 batch), Instagram handoff, Deck Engine build Fri Nov 13 from phone.
- **Week 3 (Nov 15–21):** Daily Social Run + ACQ, CompanyCam nightly, HCP warehouse.
- **Week 4 (Nov 22–28):** audit scheduled tasks for duplicates, RAM check (upgrade to 32GB if above 14GB in render), Black Friday price check Nov 27.

**Done means:** five straight days with no manual touches, every output reachable from phone, heartbeat never stale.

## Insights and open items (added in review, Oct 31)

1. **Heartbeat check is too late for the Daily Run.** The Daily Social Run starts at 3:53 AM PT. A 7 AM check means a failed 3:53 run goes unnoticed for over 3 hours. Add a 4:30 AM heartbeat check, or have the run write a start marker that the cloud check verifies.
2. **Remote Control attaches one folder at a time.** The phone can only reach what is served. Serve `C:\T1P` (not `engines\`), and start sessions from the phone against that folder. Do not assume "Link to this computer" covers subfolders.
3. **One Claude Code surface, not two.** Install either the Desktop Code tab or the CLI. Both is redundant.
4. **ChatGPT desktop has no assigned job.** Chat is covered by Claude on every device. Keep it only if a specific task needs it; otherwise drop it. This is the redundancy the owner asked to avoid.
5. **Unattended logged-in Chrome plus phone control is a high-value target.** Requirements: MFA on the Claude account; no banking or payment profiles on the hub; each Chrome profile limited to sites the engine needs; a strong Windows password even with autologon.
6. **Blocked runs need a same-day alert.** Recaps alone do not show a run blocked by 2FA or CAPTCHA. Each engine should post a phone-visible alert to Slack or Drive when blocked, not only at recap.
7. **Keep the laptop as fallback through one Deck cycle.** The plan unpairs the laptop on Nov 14. Keep it until the Friday Nov 20 Deck build succeeds from the hub.
8. **Settle the publish path once.** The Daily Social Run's `auto_api` lane and the Make/Windsor publishing decision (see the Make build spec) must point to the same publisher, or posts will duplicate.
9. **Watchdog should check process presence, not relaunch blindly.** A blind relaunch can open a second Claude Desktop instance or Chrome window and interfere with an active run.
10. **Cost is small.** Idle draw is roughly 10–15 W (about $15–25/yr). The UPS covers short outages, not long ones; a brief outage recovers via Restore on AC Power Loss.

## Known dependencies and status (as of Oct 31, 2026)

- Make.com scenario build (T1P Social spec) is paused pending the Windsor/Make route decision and connection setup by Jason.
- The Make.com MCP connector dropped and reconnected during the Oct 31 session. Verify it is connected before any Make work.
- The spec references `t1p-social-run/RUNBOOK.md`, `OPERATOR.md`, and the autonomy xlsx. These are not in this repo.
- Hub hardware has not been unboxed. Nothing in this file is verified on the box yet.
