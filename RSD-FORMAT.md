# RadioSure station files: field notes

Everything below was worked out by inspecting the files RadioSure ships with and
testing against the running application (2.2.1042). Where something was verified
by observing the app's own behaviour rather than inferred, it says so.

Corrections welcome. Some of this is not documented anywhere else I could find.

---

## The station database (`.rsd`)

Plain text, **UTF-8**, **LF** line endings, tab-separated. One station per line,
**11 fields**:

```
Title  Description  Genre  Country  Language  Url1  Url2  Url3  Url4  Url5  Url6
```

- Unused URL slots contain a single `-`.
- The six URL slots are alternates for the same station. Merging duplicate
  listings into them is worthwhile: when one stream is dead the others remain.
- A BOM is optional. The stock 2013 database has one (two, actually); the
  radiosure.fr database has none. Both load correctly.

### Line 1 is a header and is discarded

**This is the important one.** RadioSure skips the first line of a `.rsd` and
reads stations from line 2 onward.

Verified directly: a file containing N station lines reports `Stations found: N-1`.
Prepending a timestamp line to the same file makes it report all N.

The consequence is that the official database RadioSure shipped with in 2013 put
a real station on line 1 (`Recorder-radio.com`) and had therefore been silently
dropping it for its entire life. The radiosure.fr database gets this right and
writes a `yyyy-MM-dd HH:mm:ss` timestamp there. Do the same.

### `stations.rsdx`

A one-line XML file in `Stations\` naming the `.rsd` to load:

```xml
<RadioSure> <Stations> <BaseFile><DownloadName></DownloadName><FileName>stations-2026-08-02.rsd</FileName></BaseFile> </Stations> </RadioSure>
```

### Codec support

RadioSure ships a 2013 build of BASS. It plays MP3, AAC, AAC+ and OGG. It cannot
play **HLS** streams or video containers (MP4, FLV, anything H.264). Those are
worth filtering out of a generated database — roughly 4,000 of Radio-Browser's
61,000 entries — because they fail silently rather than reporting an error.

---

## `RadioSure.xml` — handle carefully

Holds favourites, history and settings, as a **single line** of UTF-8 **without
a BOM**. Two ways to destroy it, both of which I managed:

1. **`[xml]::Save()` in PowerShell reformats the entire file** and turns empty
   elements such as `<Filter_5></Filter_5>` into ones containing whitespace.
2. **`Get-Content` reads it as the system code page**, because there is no BOM.
   Round-tripping through that mangles every accented station name — `RTÉ Gold`
   comes back as `RTÃ‰ Gold`, and then gets saved that way.

If you must edit it, read and write bytes as UTF-8 explicitly and do a targeted
string replace. Better: don't. Nothing about updating stations requires it.

### `LastStationsUpdateCheck`

This field gates the app's own updater. Per Philiweb (portablefreeware forum,
Sept 2022):

> If RS is registered then the next update will be "allowed" 24 hours after this
> LastStationsUpdateCheck, and otherwise one week later for the free version.

So paid copies check daily, free copies weekly. Note that a third-party updater
which writes this field can delay the app's own update check.

