# RadioSure Station Updater

**Brings RadioSure's station list back to life.** RadioSure's own server shut
down in March 2022, so the player's built-in updater has nothing to connect to.
This script rebuilds the list from the live
[Radio-Browser](https://www.radio-browser.info) directory: about 50,000 working
stations in two minutes. Run it once by hand, or
[set it to update itself every week](#run-it-weekly).

![The updater running](screenshot-updater.png)

## 1. Get RadioSure

This updater is free, and the player is not included. The last free build, **2.2.1046**, is kept at
**[JazzfanRS/Radiosure-station-database](https://github.com/JazzfanRS/Radiosure-station-database)**
(`RS-2.2.1046-setup.exe`). [radiosure.fr](https://www.radiosure.fr) is the
community hub, and has a database rebuilt daily if you would rather not run a
script.

- **Do not pay anyone for RadioSure.** Copies are sold, usually inside a paid
  skin pack with the player included. Nobody has the right to resell the player,
  and a repackaged installer from a stranger is risky. Use the link above.
- **If you own the paid version, keep it.** Paid and free builds are numbered
  separately, so the free 2.2.1046 is *not* an upgrade over a paid 2.2.1042.
  The updater works with both.

## 2. Run the updater

1. Copy `Update-RadioSureStations.ps1` and `Update Stations.cmd` into the
   folder with `RadioSure.exe`.
2. Close RadioSure.
3. Double-click **`Update Stations.cmd`**.

Your old list moves to `Stations\_previous\`. `RadioSure.xml`, which holds your
favourites, history and settings, is never touched.

If Radio-Browser is busy (`502` or `503`), the script tries another mirror and
retries after waiting. If the download looks incomplete, it stops and keeps your
current list. Try again later.

## What it changes in the list

- Drops HLS and video streams. RadioSure's 2013 audio engine can't play them,
  and they fail with no error.
- Merges duplicate listings of a station into its six backup URL slots.
- Builds Genre from Radio-Browser tags, the most common tags first.
- Puts tags, codec, bitrate and homepage in Description, which the filter box
  searches.

## Options

```
.\Update-RadioSureStations.ps1 -DryRun              # build it, install nothing
.\Update-RadioSureStations.ps1 -MaxStations 30000   # keep only the most popular
.\Update-RadioSureStations.ps1 -BackupDir "D:\Backups\RadioSure"
.\Update-RadioSureStations.ps1 -Scheduled           # unattended, see below
```

`-BackupDir` saves a copy of `RadioSure.xml` after every successful run and
keeps the last 12. Recommended: the station list rebuilds in two minutes, but
your favourites can't be rebuilt.

## Run it weekly

This is off until you set it up: paste the block below into PowerShell once.

In `-Scheduled` mode it shows no prompts and writes to `update-log.txt`. It
skips the run if the list is under six days old, and waits if RadioSure is
open. A task that repeats through the day will run once the player is closed.
No admin rights needed. Change the path in the first line:

```powershell
$rs = "D:\RadioSure"        # the folder RadioSure.exe is in
$action = New-ScheduledTaskAction -Execute "powershell.exe" `
  -Argument "-NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File `"$rs\Update-RadioSureStations.ps1`" -Scheduled" `
  -WorkingDirectory $rs
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At 9am
$rep = (New-ScheduledTaskTrigger -Once -At (Get-Date) `
  -RepetitionInterval (New-TimeSpan -Hours 2) `
  -RepetitionDuration (New-TimeSpan -Hours 12)).Repetition
$trigger.Repetition = $rep
$settings = New-ScheduledTaskSettingsSet -StartWhenAvailable -MultipleInstances IgnoreNew
Register-ScheduledTask -TaskName "RadioSure Station Update" `
  -Action $action -Trigger $trigger -Settings $settings -Force
```

## If something goes wrong

Every run, scheduled or not, adds to **`update-log.txt`** next to
`RadioSure.exe`: times, station counts and the exact text of any error.

```
2026-08-02 09:57:02  WARN: Mirror failed: The remote server returned an error: (503) Server Unavailable.
2026-08-02 09:57:02  WARN: Waiting 15 seconds before retrying (the server throttles bulk downloads) ...
2026-08-02 10:00:46  Done. 50103 stations installed. Start RadioSure.
```

## Requirements

Windows PowerShell 5.1, which comes with Windows 10 and 11, and an internet
connection. Nothing to install.

## File formats

[`RSD-FORMAT.md`](RSD-FORMAT.md) covers the `.rsd` station file,
`stations.rsdx` and how to handle `RadioSure.xml` safely, including that
RadioSure **skips line 1** of every `.rsd`.

## Credits and licence

- **Radio? Sure!** by TheBestware Studio, no longer developed.
- **[radiosure.fr](https://www.radiosure.fr)** and the RB2RS converter, by
  **Philiweb / GHbasicuser**, who has kept RadioSure supplied with stations
  since 2022.
- **[Radio-Browser](https://www.radio-browser.info)**, the free community
  station directory this uses. Corrections sent there help everyone.
- **[JazzfanRS/Radiosure-station-database](https://github.com/JazzfanRS/Radiosure-station-database)**
  keeps the last free installer and the final official 2022 database.

MIT licence. Looking for skins? See
[radiosure-revival](https://github.com/SilentFrequency/radiosure-revival).
