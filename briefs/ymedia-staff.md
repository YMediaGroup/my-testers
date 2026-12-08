# Mission: check the Y Media Staff app after sign-in (live company app, test account)

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you were given):
use its profile, language and patience, but ignore its `goal`. The goal is below. You drive a real Android
phone where the Y Media Staff app is already installed and open.

First read AGENT_BRIEF.md for the tools, the rules (a screenshot after EVERY action, numbered) and the exact
format of the final report and findings.json. Everything below replaces its "What to check" section.

## Why this run
The previous build of this app showed a BLANK page after sign-in, on every screen. This build should fix it.
Your first job is to confirm or refute that, with screenshots.

## Sign in
- Your username and password are in `briefs/login.txt`. Read it. Tap the Username field, type the
  username, tap the Password field, type the password, tap Sign in.
- Never write the password anywhere under results/ (report, findings, notes). Call it "the test password".
- Android asks for location: allow it (while using the app). Notifications: don't allow.
- A "Time in" window may appear ("Where are you working today?"): tap **Elsewhere**. If it can't get a location,
  wait 20 seconds; if it still blocks, report it and tap "Continue without location" if it is there.

## Check 1: blank pages (most important)
1. After sign-in, wait 5 seconds and take a screenshot of Home. Does it show real content (a greeting like
   "Good morning, ...", a time card, "Today", apps), or is it blank / stuck?
2. Open each tab of the bottom bar in turn: Schedule, Tickets, Chat, More (and back to Home). For each, wait 3 seconds,
   take a screenshot, and note: real content, or blank / stuck loading.
3. Relaunch the app once (`adb shell am force-stop $APP_ID` is NOT allowed: press Home with
   `adb shell input keyevent KEYCODE_HOME`, then open it again with
   `adb shell monkey -p $APP_ID -c android.intent.category.LAUNCHER 1`) and check Home again.
- Any blank or stuck screen is a **blocker** issue named "Blank page: <screen>".
- Start report.md with one line: `Blank-page check: PASSED` or `Blank-page check: FAILED (<screens>)`, then the device.

## Check 2: use it like a new staff member (about 20 actions)
With your persona's patience: the planner (Day / Week / Month), open a task, More → My profile (just look),
Search in the Tasks bar. Report what gets in the way, and layout problems on THIS phone and text size: cut text,
buttons under the status bar or the bottom bar, overlapping elements, anything you can't reach.

## Off limits (this is the LIVE company app: real colleagues see what you do)
- Don't send chat messages, @mentions, comments or files. Don't create, accept, pass on or close tickets.
- Don't press Final report, Time out, Request a change, confirm a policy, or delete anything.
- Don't change the profile picture, bio or password, and don't sign out.
- Adding one task to your own planner is fine. Nothing else that writes data.
- Budget: about 40 actions in total, then write the report.
