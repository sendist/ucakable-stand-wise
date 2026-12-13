# HANDOFF — StandWise

Written 2026-12-13 so another AI coding tool can pick this up. The repo has no README
or CLAUDE.md; this file is the only guide.

## What it is

An iPhone app (with a Home Screen widget) for people who stand or walk a lot at work
and have foot pain such as plantar fasciitis. It reads steps and stand time from
Health and upcoming events from Calendar, shows how much "foot load" is left today
(safe / warning / caution), sends reminders before heavy days, and lets the user log
pain episodes and see them next to activity in Statistics.

Apple Developer Academy team project (team "ucakable", 6 people), May 2026. The repo
belongs to a teammate (github.com/sendist/ucakable-stand-wise). The owner of this copy
built the Pain Log page (PR #3) and the statistics/stretching colour and layout fix
(commit `fd1e820`, PR #17); the rest was built by teammates.

## Stack

- Swift / SwiftUI, deployment target **iOS 26.0**, iPhone.
- SwiftData models: `User`, `PainLogEntry`, `Item` (template leftover).
- HealthKit (step count, Apple stand time, sleep), EventKit (calendar events),
  UserNotifications (caution/warning reminders).
- WidgetKit extension `Indicator` (AppIntent timeline, safe/warning/caution widgets,
  plus template Control and Live Activity files).
- URL scheme `standwise://pain-log` opens the pain log (used by notifications/widget).
- No third-party packages.

## How to run and build

1. Open `StandWise.xcodeproj`, scheme `StandWise`.
2. Set your own signing team for the app and the `Indicator` extension (see Known
   issues: the project mixes two teams and two bundle IDs).
3. Run on an iPhone for real data. HealthKit stand time and steps are mostly empty in
   the Simulator; add sample data in the Simulator's Health app if needed.
4. Grant Health and Calendar access during onboarding.

## Folder structure

```
StandWise/            app entry (StandWiseApp.swift: splash, onboarding, deep link), ContentView,
                      SplashScreen, ActivityEditorView, entitlements
Data/                 HealthManager, EventManager, NotificationManager, models (User, PainLogEntry,
                      ActivityItem, Item)
Feature/Onboarding/   Welcome, Plantar survey, Profile setup, Health and Calendar access, Success
Feature/Home/         HomeView, HomeFeatureView, ActivityCard, ConditionSelectionButton, PainLog, SnoozeView
Feature/Statistics/   StatisticsScreen (activity + pain log data)
Feature/Stretching/   StretchingScreen (placeholder)
Indicator/            widget extension
```

## Current state (2026-12-13)

- Development ended 2026-05-28 with PR #17 merged into `main`. All 17 PRs are merged.
- This local copy is on branch `usen` (the owner's branch, same commit that PR #17
  merged). Local `main` is 56 commits behind `origin/main`; run `git pull` on `main`
  before starting new work.
- Many old feature branches remain on the remote (`Husni`, `aura`, `bjir`, `cia`,
  `sendis-*`, `implement-*` …); all are merged.
- Uncommitted local changes are only `.DS_Store` and Xcode user state.

## Key decisions

- Foot load is estimated from Health steps and stand time against a daily capacity,
  shown as three states (safe, warning, caution) in the app and widget.
- Calendar events flag "heavy activity ahead" days so reminders come before them.
- Pain is logged with location, severity, optional context and that moment's steps
  and stand time, so Statistics can relate pain to load.
- Onboarding starts with a plantar-pain survey and profile, then permissions.

## Next steps

- Build the Stretching screen (currently a "being prepared" placeholder).
- Decide whether the project continues; if so, fix the signing setup and the issues
  below before any TestFlight build.

## Known issues

- Signing is inconsistent: Debug uses team `9252PFRQD2` and bundle ID
  `com.chusenkamaludin.StandWise`; Release uses team `4JUFXF99LG` and
  `com.ucakable.StandWise`. The widget extension has the same split.
- Typos in Info.plist strings: `NSHealthShareUsageDescription` starts with "tandWise"
  (missing "S"), and `NSHealthClinicalHealthRecordsShareUsageDescription` is a
  placeholder "p" (remove it unless clinical records are really used — App Review
  rejects unused health-records access).
- `.gitignore` only ignores `.DS_Store`, so Xcode user state (`xcuserdata`,
  `*.xcuserstate`) is tracked and shows up as changes.
- `Item.swift` and the widget's Control/Live Activity files are Xcode template
  leftovers.
