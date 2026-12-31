# ref: how to work here

RefTime, a soccer referee app: the watch runs the match, the iPhone sets it up and reports
after. Live on the App Store (US only) as "Brisaloca RefTime". Rules and traps only.

## What to read

- `HANDOFF.md`: how the pieces work, and the numbered traps. Read them before touching the apps.
- `SCOPE.md`: decisions, and what is left to build. `APPSTORE.md`: the listing and what Apple was told.
- These files mix October and November. For what is live, trust `git log` and App Store Connect, not a "next action".

## Where things are

- `RefKit/`: every rule of the match, tested here on Linux. **Put logic here.**
- `Apps/Ref/Sources/Ref` (iPhone) and `Sources/RefWatch` (watch): screens and Apple's parts.
  They compile only on GitHub's Macs, so a mistake there costs a round trip.
- `server/`: the Worker `reftime.brisaloca.com` (D1 `reftime`): privacy and support pages, optional backup.
- `renders/`: pictures of the screens, replaced in place.

## Commands (from the repo root)

```bash
swift test --package-path RefKit                         # seconds
(cd server && npm test)                                  # run it before a server deploy
gh workflow run ref.yml -R keveduardo/ref -f render=true   # pictures of every screen
gh workflow run ref.yml -R keveduardo/ref -f upload=true   # ship to TestFlight
gh run watch <id> -R keveduardo/ref
```

A push that touches the apps or RefKit also builds both apps. Ship first, then ask for pictures:
together they wait for the same few Macs. `HANDOFF.md` has the steps to put pictures in `renders/`.

## Rules

- **The repo is PUBLIC.** No keys, and no real names of players, referees or children, in code, tests,
  pictures or commit messages. Never add a `pull_request` trigger: a stranger's copy could reach the signing keys.
- **A match is never lost.** Its events are only added to: undo is a new event, nothing is deleted. Save
  and send the result before waiting on Apple Health. A 6 PM match was lost once by waiting.
- The clock, score and report are worked out from the events and the time now, never counted by a timer.
- Three taps at most to record anything on the watch, with no phone and no signal.
- Heart rate, distance, routes and the field's location never go to the server. The privacy page promises it.
- Phones and watches update at different times: both must read what an older version sends or saved.
- US only, with no EU trader status, by choice. Don't raise it.
- Server: `npm run migrate:remote` on its own first, then `npm run deploy`.

## Before saying it's done

1. RefKit tests pass, with a new one for any rule that changed.
2. The GitHub run is green, read to the end.
3. For a screen: show Kevin the picture. Say what only a real match can prove (alarms with the wrist
   down, GPS, recovering after a crash).
4. For a watch fix: have him check Settings > Watch > **Builds** first. The watch often stays on the old
   build after the iPhone updates. Reinstalling it erases matches not yet sent to the phone.

## Releasing

- Once a version is approved, raise `MARKETING_VERSION` in `Apps/Ref/project.yml` before the next build,
  or Apple refuses it. The build number is the GitHub run number; leave it alone.
- Every Wednesday a job ships a new TestFlight build if the last one has 30 days or less left. It fails
  if the version wasn't raised.
- The signing key must be Admin. App Review takes one attachment, so join videos into one.

## Traps

- GitHub tests with Swift 6.0 and this box has a newer one, so a pass here can fail there. Numbers like
  `45 * 60` are the usual cause (`HANDOFF.md`, traps 1 and 2).
- A Mac job that fails at 15 minutes with no steps never got a Mac. Run it again.
- The page lists for pictures are in `ref.yml` and in each app's `RenderDemo.Page`. Change both.
