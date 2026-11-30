---
# =====================================================================
#  EXAMPLE FILE — not used on the site
# =====================================================================
#  This is a filled-in desktop file that uses every field, with notes.
#  It is NOT listed in desktop/files.json, so it never shows up.
#
#  To see what it looks like: add "_example.md" to desktop/files.json,
#  refresh the page, then remove it again when you're done.
#
#  To make your own: copy this file (or _template.md), rename it,
#  e.g. "iron-will-devlog.md", edit it, and add the new name to
#  desktop/files.json. The order in files.json is the order of the
#  desktop icons.
#
#  ---------- WHAT IS THE "ID"? ----------
#  The ID is the file's name without ".md", in lowercase:
#     welcome.md     ->  welcome
#     two-robots.md  ->  two-robots
#     experience.md  ->  experience
#  This file's ID is "_example".
#
#  The ID is NOT title, file or label below. Those are only what
#  people see, and you can change them any time. The ID is how the
#  site finds a file:
#     folder: experience   = "put me in the file whose ID is experience"
#     #contact             = a button/link that opens the file whose
#                            ID is contact
#     Start menu           = index.html opens welcome, experience,
#                            projects, skills and contact by their IDs
#
#  Name files with lowercase letters and dashes instead of spaces,
#  e.g. iron-will-devlog.md.
#  If you RENAME a file, its ID changes too, so also update:
#     - its name in desktop/files.json
#     - any "folder:" lines that point to it
#     - any #id buttons or links that point to it
#     - the Start menu in index.html, if it's listed there
#
#  Rules for this header (between the two --- lines):
#   - one setting per line, written as   name: value
#   - lines starting with # are notes and are ignored
#   - leave out any line you don't need; everything is optional
# =====================================================================


# ---------- NAMES ----------

title: Example Window
#   Heading at the top of the window.

file: example_window.txt
#   Name on the window's title bar and its taskbar button.
#   Tip: a fake extension (.txt, .exe, .log, .mov) adds to the look.

label: Example
#   Text under the icon on the desktop or in a folder.
#   If left out, "file" is used.

description: Made up · Nov 2026
#   Small gray line under the heading. Good for dates and places.


# ---------- TYPE ----------

type: text
#   What kind of thing this is:
#     text   - a normal window: heading, description, text, tags, buttons
#     image  - same as text, but the picture is bigger by default
#              (260px tall, window 360px wide)
#     folder - a window that lists every file whose "folder:" is
#              this file's ID. Its status bar counts them for you.
#     link   - only an icon. Clicking it opens "url" in a new tab.
#              It has no window and doesn't use memory.
#     stats  - big number boxes from "stats" (like the Trash window)
#     video  - same as text, but the video is bigger by default
#              (200px tall, window 360px wide) and the icon is a film


# ---------- WHERE IT SHOWS UP ----------

desktop: yes
#   yes = put an icon for this on the desktop.

folder: experience
#   ID of a folder file to show this in, e.g. experience or projects.
#   A file can be on the desktop AND in a folder.

open: yes
#   yes = this window is already open when the page loads.

x: 40
y: 25
#   Where the window first appears, as a % of the desktop
#   (x = from the left, y = from the top). Only matters for windows
#   that start open; others appear stacked near the middle.

width: 320
#   Window width in pixels. Defaults: 300, folders 400, images 360.


# ---------- LOOK ----------

icon: star
#   Icon for the title bar, desktop and folders. Choices:
#     doc, folder, star, mail, trash, game, vr, chart, cube, link,
#     clock, cal, meter, slides, feed, puzzle, video
#   If left out, it's picked from the type
#   (text = doc, image = slides, folder = folder, link = link, stats = chart).

image: assets/img/example.jpg
#   Picture at the top of the window, as a path from the site's top folder.
#   Until the file exists, a striped box says "drop assets/img/example.jpg".

height: 140
#   Picture height in pixels. Default: 140 (260 for type: image).

image-pop: 40
image-size: 330
image-x: 68
image-y: 43
#   Optional. For a cut-out picture (a PNG with a transparent background)
#   that pops out of the top of its frame, like the character in
#   two-robots.md. Leave all four out and the picture simply fills the frame.
#     image-pop  = how many px the picture may rise above the frame.
#                  The window adds that much space above the frame.
#     image-size = how wide the picture is drawn, in px. Bigger = zoomed in.
#     image-x    = where the CENTER of the picture sits, as % of the frame
#                  width: 0 = left edge, 50 = middle, 100 = right edge.
#     image-y    = which point of the picture lines up with the BOTTOM edge
#                  of the frame, as % from the picture's top. In
#                  two-robots.jpg her waist is 43% down, so 43 cuts her off
#                  at the waist. 100 = the picture's bottom edge.
#   Tip: change one number at a time and refresh to see the effect.

caption: My first playtest booth. Over 40 people tried the demo!
#   Clicking a photo (in its window or in the Slide Show) opens it big in
#   the photo viewer, with this file's title, description and caption.
#   The caption can use **bold**, *italics* and [links](https://...).
#   If there's no caption, the viewer shows the window's main text instead.
#   From the Slide Show, the viewer also adds a button to open this window.

slideshow: yes
#   The Slide Show gadget in the sidebar cycles through every file's
#   "image", in files.json order. Write  slideshow: no  to leave this
#   file's picture out (handy for cut-outs that look odd in a frame).
#   Leaving the line out is the same as yes.
#   Photos that don't belong to any window can be added to EXTRA_SLIDES
#   near the top of the gadgets script in index.html.

video: assets/TRU/concept-1.mp4
#   A video player at the top of the window (under the picture, if any).
#   Either:
#     - a file in the site, e.g. assets/TRU/concept-1.mp4
#       (.mp4 works in every browser; .webm works in most).
#       Until the file exists, a striped box says "drop assets/...".
#       GitHub won't take files over 100 MB, so keep clips small.
#     - or a YouTube link (youtube.com/watch?v=..., youtu.be/...,
#       or youtube.com/shorts/...), which embeds YouTube's player.
#       Best for long or big videos.
#   Videos pause when their window is minimized or closed.
#   A window with a video uses 12 MB of RAM by default.

video-height: 200
#   Video height in pixels. Default: 170 (200 for type: video).

poster: assets/TRU/concept-1.jpg
#   Optional picture shown before the video plays (files only, not YouTube).

loop: no
#   yes = the video starts over when it ends (files only).
#
#   CONCEPT VIDEOS: desktop/TRUConcepts.md is a folder (ID truconcepts)
#   inside the TRU folder. To add a video, put the .mp4 in assets/TRU/,
#   copy desktop/tru-concept-1.md, rename it (e.g. tru-concept-2.md),
#   change its video/title/text, and add the new name to files.json.

max-height: 300
#   Optional. Once the window's content is taller than this many pixels,
#   it stops growing and gets a scrollbar instead. Scroll it with the
#   mouse wheel or drag the bar. Leave it out and the window grows to fit.
#   The title bar and bottom status bar always stay in view.

big-title: no
#   yes = large heading, like "Hi, I'm Sir Dags" in welcome.txt.

ram: 6
#   How many MB of memory this window uses while it's open
#   (minimized still counts). Default: 12 with a video, 9 with an image,
#   6 otherwise.
#   The RAM Usage gadget adds these up; past 70% everything lags.


# ---------- CALENDAR & DAILY LOG ----------

date: 2026-11-29
#   Puts this file on the Calendar gadget. Write it as YEAR-MONTH-DAY,
#   with two digits for month and day (2026-03-07, not 2026-3-7).
#   For several days, separate them with commas:
#     date: 2026-11-29, 2026-12-05
#   That day gets a red dot on the calendar. Clicking it opens this file
#   (a link file opens its website). If several files share a day, a
#   list of them opens instead. Use ‹ › on the calendar to change month.
#   Any type can have a date: text, image, link, even a folder.

sort: newest
#   Only for folders. Orders the files inside by their date:
#     newest = most recent first   oldest = earliest first
#   Files without a date go last. Without "sort", the folder uses the
#   order of desktop/files.json.
#
#   DAILY LOG: desktop/daily.md is a folder with "sort: newest".
#   To log a day, copy desktop/2026-11-29.md, rename it to the new date
#   (e.g. 2026-11-30.md), change its date/title/text, and add the new
#   name to desktop/files.json. It shows up in the Daily folder AND on
#   the calendar.

# ---------- EXTRAS ----------

tags: Godot, Go, XR
#   Small tag chips under the text, separated by commas.

buttons: Open welcome = #welcome, Email me = mailto:laura.pe.webb@gmail.com, GitHub = https://github.com/Sir-Dags
#   Buttons at the bottom, separated by commas, each written as
#   Label = target. Targets:
#     #id            opens that window (e.g. #contact, #projects)
#     https://...    opens a website in a new tab
#     mailto:...     opens an email

status: left side | [a link](https://github.com/Sir-Dags) | right side
#   Gray bar along the bottom of the window. Use | to split it into
#   sections. Sections can have **bold** and [links](https://...).

url: https://github.com/Sir-Dags
#   Only used by type: link. Where the icon goes when clicked.

stats: 3 = bags of trash, 4.5 = miles walked
#   Only shown for type: stats. Number boxes, separated by commas,
#   each written as  number = label.
---
Everything below the second --- line is the main text of the window.

Leave a **blank line** between paragraphs.
Pressing Enter once starts a new line,
like these three lines.

### Keeping spaces and columns

Normal text squeezes extra spaces into one. To keep every space exactly as you typed it (handy for schedules and lists that line up), put the lines between two lines of three backticks. It shows in a box with an evenly spaced font:

```
Game Lens        - 11/10/26 19:00 CDT
Crimson Blades   - 11/22/26 10:30 CDT
20 Minute Gamer  - 11/29/26 14:00 CDT
```

Inside a box, **bold**, links and tags aren't applied; it shows exactly what you typed.

To make a long box scroll, put a number right after the opening three backticks, with no space (the box below starts with three backticks and 85). Once the box is taller than that many pixels, it gets its own scrollbar. About 20px per line, so 85 shows roughly 4 lines:

```85
Line 1
Line 2
Line 3
Line 4
Line 5
Line 6
```

You can write **bold**, *italics*, and [links to websites](https://github.com/Sir-Dags). A link that starts with # opens a window instead, like [this one to the welcome window](#welcome).

### Smaller headings start with ###

- Bullet points start with a dash and a space
- Keep them on lines right next to each other
- Each one can have **bold** or [links](#contact) too

### Tag lines

A line that starts with "tags:" turns into tag chips, which is handy when you want more than one group (see skills.md):

tags: Python, Java, C++

Anything that isn't one of these is shown as plain text, so it's safe to write normally. HTML tags like <b> show up as typed rather than being run.
