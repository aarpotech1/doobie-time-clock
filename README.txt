CAPTAIN RICK'S DECK CLOCK
by AARPOTECH · Lansing, Michigan · 2026

(The program was first built as "The Doobie Time Clock." Rick
renamed it on 2026-12-23: it is Captain Rick's Deck Clock now.
The folder, the page file, and the GitHub repos keep the
original doobie-time-clock names — same program, new name on
the door.)

WHAT IT IS
----------
A digital clock with a voice, standing watch on the deck.
Big bedside-style digits, the date, the Captain's picture —
Captain Rick seated in the captain's chair on the deck of the
SS Doober — and one job it takes seriously: every hour on the
hour it says, "It's doobie time."

Open doobie-time-clock.html in any browser. That is the whole
install. (The clock face itself needs no network; the weather
watch below uses the National Weather Service when it can.)

THE HOURLY ANNOUNCEMENT
-----------------------
When the clock rolls onto a new hour (minutes and seconds at
00:00) it announces "It's doobie time" out loud, once. There is
a toggle on the page — "Announce every hour" — to turn the
hourly call-out off or back on.

ALARMS
------
Set as many alarms as you like: pick a time, add a label if you
want one, tap "Set alarm." At the alarm time the clock announces
— the label if you gave one, "It's doobie time" if you didn't —
and it keeps announcing and flashing until you tap the STOP
button. Alarms live in the page while it is open; they are not
saved when the page is closed.

RECORD YOUR OWN VOICE — RIGHT IN THE PROGRAM
--------------------------------------------
The clock has a voice memo recorder built in. No separate app,
no file-wrangling:

  1. Tap RECORD.
  2. Say "It's doobie time."
  3. Tap STOP — and hear it back, right on the page.

From then on YOUR recording is the clock's voice: the hourly
call-out, the alarms, and the DOOBIE TIME button all speak in
your voice. The status line on the page says "Your voice" when
your recording is set.

The recording is kept on the device, in the page's own storage
(IndexedDB), so it survives closing and reopening the page on
that device. It never leaves the device on its own.

Two buttons sit with the recorder:

  - DOWNLOAD MY RECORDING saves your take as a file —
    its-doobie-time.mp3, or its-doobie-time.m4a / .webm,
    whichever format the recorder actually made — so it can be
    baked permanently into the program folder (see below).
  - REMOVE RECORDING takes your voice back out; the stand-in
    voice returns.

Microphone note: when you tap RECORD, the browser will ask
permission to use the microphone. That prompt is the browser's
— allowing it is your tap to make. No permission, no recording;
everything else on the clock still works.

THE FILE SWAP — BAKING THE VOICE IN FOR GOOD
--------------------------------------------
A recording file can also live next to the page. Put a file
named its-doobie-time.mp3 in the same folder as
doobie-time-clock.html (the clock also looks for
its-doobie-time.m4a, .webm, and .ogg), reopen the page, and the
clock plays that file instead of the stand-in voice. The
download button above makes exactly this file from your
in-page recording.

Voice order, first to last: a recording made in the page,
then a voice file next to the page, then the stand-in device
voice. The status line always says which voice is loaded.

THE STAND-IN VOICE
------------------
Until a recording is set, the voice is a stand-in: the device's
own speech voice (the speechSynthesis built into the phone or
computer) saying exactly "It's doobie time."

DOOBIE TIME ANYTIME
-------------------
The big DOOBIE TIME button on the page plays the announcement
whenever you tap it — Rick's own words for it: "Put a button on
there that'll repeat my voice so you can have doobie time
anytime." No waiting for the hour.

WEATHER WATCH — NATIONAL WEATHER SERVICE
----------------------------------------
While the page is open, the clock keeps a weather watch for
the Captain's home waters — Lansing / Holt, Michigan
(42.6915, -84.5484), the same National Weather Service source
as Captain Rick's Weather Monitor. Every five minutes it asks
api.weather.gov for the active alerts at that point, and the
Weather Watch card on the page shows the last check and how
many alerts are up.

If a SEVERE alert is in force — severity Extreme or Severe: a
tornado warning, a severe thunderstorm warning, and the like —
the clock raises a weather alarm: a red banner flashes with
the alert, and the alert is read aloud, repeating until you
tap STOP. Weather alerts are read in the device voice on
purpose: the words of the alert are what matter, and a
recorded call-out can't carry them.

The LISTEN TO WEATHER RADIO button opens NOAA's Weather
Radio page (weather.gov/nwr) — the official place to find and
hear the weather radio for this area. Straight talk: no direct
Lansing-area radio stream could be verified working when this
was built, so the button links to the official page instead of
pretending a dead stream plays.

ONE HONEST LIMIT
----------------
The page has to be OPEN for it to speak — and to watch the
weather. Phone browsers put closed pages to sleep, so a closed
clock can neither announce nor watch the sky. Leave it open —
on a nightstand, on a desk — and it will talk on the hour and
keep its watch.

No price has been set for this program.

Captain Rick's Deck Clock, by AARPOTECH

SHIP'S BELL & DECK SOUNDS (added 2026-12-23, recompile pass)
------------------------------------------------------------
A "Ship's Bell & Deck Sounds" card now stands on the page:

  - SHIP'S BELL (toggle, off until you turn it on): the
    traditional watch pattern — one bell at the first half hour
    of a four-hour watch up to eight bells at the watch's end,
    struck in pairs — rung on the half hour and the hour. The
    bell is synthesized in the page (Web Audio); there is no
    sound file. RING THE BELL NOW rings the count for the
    current half hour on tap.
  - BUTTON CLICK SOUNDS (toggle, on): every button on the page
    sounds a short tick — a sound for everything.
  - KEEP SCREEN AWAKE (toggle, off until you turn it on): asks
    the browser to hold the screen on while the clock stands
    watch. The browser releases the hold when the page is
    hidden; the clock asks again when you come back. Browsers
    without the Screen Wake Lock API simply don't hold — the
    clock itself works the same.

Third-party references consulted for these additions (technique
and the traditional pattern only — no outside code, sound, icon,
or font is embedded) are credited in THIRD-PARTY-NOTICES.txt,
which ships in this folder.


THE CAPTAIN'S COMPILED NOTES
----------------------------
The Captain's own notes for this build — compiled and edited
from the note papers in this folder — stand in COMPILED-NOTES.txt,
distributed with her papers under the house Notes Law
(December 23, 2026).

=====================================================================
TESTERS WANTED — CAPTAIN RICK'S DECK CLOCK
=====================================================================
The Captain is asking for testers, and for design help, to bring
her up to par.

What to test: the hourly strike; the alarm; and her voice on phone and computer speakers.

How to report: open an Issue on her GitHub repo and say what you
pressed, what happened, and your device and browser. Design help
is welcome by the same road.

THE CAPTAIN'S PROMISE: testers and design helpers whose work lands
in the build will be mentioned in the final build for their
attributes — your name in her credits, for what you gave.



FCC NOTICE — RECEIVE-ONLY SOFTWARE. This program is software only. It
contains no radio transmitter and no radio receiver, it emits no
radio-frequency energy, and it is not a radio frequency device under
47 CFR 2.801 or 47 CFR Part 15; no FCC equipment authorization is required
for this software, none is held for it, and AARPOTECH claims no FCC
certification, approval, or endorsement for it. The program reads data
published for the public (such as USGS and NASA feeds) and plays, by link,
the streams that licensed stations publish for the public, over your own
device's internet connection; the stations — not this program — hold the
FCC licenses for their transmissions. Any radio hardware you use with this
program (your telephone, or a receiver or antenna you supply) is the
equipment of its own manufacturer, which is responsible for that hardware's
compliance with Part 15 of the FCC Rules; the maker of this software is not
the manufacturer of your hardware. Operation of any radio frequency device
is subject to the condition that it must not cause harmful interference
(47 CFR 15.5). This software is not designed or marketed to receive
cellular telephone frequencies, and it must not be used to intercept
private communications (47 CFR 15.9 and 15.121; 18 U.S.C. 2511;
47 U.S.C. 605).

AARPOTECH · SEAL OF INTEGRITY — True words in the papers. Honest counts
on the bench. Nothing forced on anybody.
We will not be compromised.
