# Eternal Mists bulk uploader

Publishes every combat log you have ever recorded to [eternalmists.app](https://eternalmists.app),
once. It scans your arcdps folder, shows you what would go and how long it takes, uploads each log
to [dps.report](https://dps.report) at a pace it accepts, hands the links to Eternal Mists, and
resumes where it stopped if you close it.

The in-game addon covers your logs from the day you install it. This covers the years before.

Three releases, one behaviour. Pick whichever you trust and can read:

| Release | Needs | Get it |
|---|---|---|
| **Windows app** — `EternalMists.BulkUploader.exe` | Windows 10/11, nothing else | [Releases](../../releases/latest) |
| **Python script** — `em_upload.py` | Python 3.10 or newer, no packages | [Releases](../../releases/latest) |
| **PowerShell script** — `em-upload.ps1` | Windows PowerShell 5.1 or PowerShell 7, no modules | [Releases](../../releases/latest) |

All three keep the same two small files beside them, `em-upload.settings.json` (your tokens and
folder) and `em-upload.journal.json` (what has been done), so you can start with one and carry on
with another.

## Before you start

1. **Your companion token.** On eternalmists.app: Profile → Companion token → Generate. It tells
   the site who is uploading. It is the same token the in-game addon uses.
2. **A dps.report user token (optional, recommended).** It groups your uploads under one identity,
   and it lets the tool reuse links dps.report already holds so those files are not uploaded twice.
   - If arcdps already uploads for you, use *its* token (arcdps settings → Uploads). The tool looks
     for it in `arcdps.ini` too.
   - Otherwise get a fresh one: the app has a button for it; from a terminal open
     <https://dps.report/getUserToken> and copy the `userToken` value. A fresh token knows nothing
     of past uploads, which is fine — it only means nothing gets reused.
3. **Your arcdps log folder.** Normally `Documents\Guild Wars 2\addons\arcdps\arcdps.cbtlogs`; the
   tool finds it on its own, including when OneDrive has moved Documents.

## The Windows app

Download `EternalMists.BulkUploader.exe`, put it in a folder of its own (it writes its two files
beside itself), run it. Windows may warn about an unsigned app the first time; "More info → Run
anyway". Five steps:

1. **Setup** — paste the companion token and press Check (a saved token is checked as the app
   opens); Scan unlocks once the token is valid and the folder exists. Optionally the dps.report
   token ("Get a token from dps.report" fetches one, "Use the one arcdps has" reads arcdps.ini).
2. **Scan** — reads every file's header (a minute or two for a big folder). Nothing is uploaded.
3. **Plan** — how many files there are, how many the site already has, how many are not encounters
   the site takes, and how many would upload, with the time it takes. Untick wipes or golems, or set
   a date, if you want less. Press **Upload**.
4. **Upload** — one log every five seconds, each link handed to the site in batches of fifty. Stop
   whenever you like; the next run continues.
5. **Done** — what was uploaded, reused, rejected or failed. Failed logs are retried once on the way
   and listed; run again to retry them.

The site processes what it receives at about 2,900 logs a day, so a large upload appears on your
profile over the following day.

If something goes wrong, the message says which service and which call, and the details are in
`em-upload.log` beside the app (the Log button, bottom left). Attach that file when you report a
problem; tokens are blanked in it.

## The Python script

```
python em_upload.py                      # scan, show the plan, ask, upload
python em_upload.py --since 2024-01-01   # only logs from that date
python em_upload.py --no-wipes           # kills only   (--no-kills, --no-golems likewise)
python em_upload.py --plan               # scan and show the plan, upload nothing
python em_upload.py --yes --quiet        # unattended, one line per phase
```

Tokens: `--token` (or the `EM_TOKEN` environment variable) and `--dps-token` (or
`DPS_REPORT_TOKEN`); `--new-dps-token` asks dps.report for a fresh one. Both are remembered in
`em-upload.settings.json`. `--folder` overrides the log folder, `--pace` the seconds between
uploads (default 5). Stop with Ctrl+C; run again to continue.

## The PowerShell script

Windows refuses downloaded scripts by default ("running scripts is disabled on this system").
Either run it through a bypass each time:

```
powershell -ExecutionPolicy Bypass -File .\em-upload.ps1
```

or allow it once and run it directly from then on:

```
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
Unblock-File .\em-upload.ps1
```

```
.\em-upload.ps1                          # scan, show the plan, ask, upload
.\em-upload.ps1 -Since 2024-01-01        # only logs from that date
.\em-upload.ps1 -NoWipes                 # kills only   (-NoKills, -NoGolems likewise)
.\em-upload.ps1 -Plan                    # scan and show the plan, upload nothing
.\em-upload.ps1 -Yes -Quiet              # unattended, one line per phase
```

`-Token` / `$env:EM_TOKEN`, `-DpsToken` / `$env:DPS_REPORT_TOKEN`, `-NewDpsToken`, `-Folder`,
`-Pace`.

## Updating

Each release checks for a newer one when it starts (one call to this repo's releases; offline is
fine, it just skips). The app shows "x.y.z is available" with an Update button under its version;
it downloads the new exe beside itself, swaps the files and restarts. The scripts print the same
line and ask before replacing their own file and running again with the same arguments; `--yes`
/ `-Yes` answers for you, `--no-update` / `-NoUpdate` skips the check.

## What it does with your files

- It reads each log's header locally to learn the boss, when the fight started, and whether it
  was a kill. Logs arcdps writes for WvW and open world (boss id 0, 1 or 2) are never uploaded;
  the site does not take them.
- With a dps.report user token, it asks dps.report which of your files it already holds (by boss
  and start time; those are your own uploads) and takes their links, then asks the site which of
  those links it already has. A file the site already has is skipped; a file dps.report has but
  the site does not is published without a second upload. It never skips a file because someone
  else's log of the same fight is on the site: every player's log of a fight is kept.
- It uploads the rest to dps.report, which parses them and returns a link. Without a token
  everything uploads; dps.report recognises a file it already has and the site skips a link it
  already holds, so nothing doubles, it just takes longer.
- It sends the links to eternalmists.app. The site fetches the parsed report from dps.report; your
  file never goes to the site directly.
- Everything it did is in `em-upload.journal.json`. Keep it: a later run only uploads what is new.
- If the site or dps.report cannot answer one of the "what do you already have" questions, the
  plan says so and goes on without that knowledge: nothing is lost, the site skips duplicates
  after upload. A dps.report token that has never uploaded is normal ("holds no uploads yet").

Your tokens go only to the two services they belong to. Read the code; it is written to be read.

## Building from source

The source lives in the Eternal Mists app repository under `src/Client/BulkUploader/`: the Core
library, the WPF app, and the two scripts. `dotnet publish src/Client/BulkUploader/App -c Release`
produces the portable `.exe`; the scripts are copied as they are. Releases here are tagged with
the version all three carry.
