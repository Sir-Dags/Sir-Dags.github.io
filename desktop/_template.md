---
# ================= DESKTOP FILE TEMPLATE =================
# Copy this file, rename it (e.g. my-thing.md), fill it in,
# then add the new file name to desktop/files.json.
# The file name (without .md) becomes its id, used by
# "folder:" and by "#id" links/buttons.
# Lines starting with # are notes and are ignored.
# Delete any line you don't need.

# --- Basics ---
title: Big heading inside the window
file: my_thing.txt
# file = name on the title bar and taskbar
label: My Thing
# label = text under the icon (defaults to "file")
type: text
# type = text | image | video | folder | link | stats
description: Small gray line under the heading (dates, place, etc.)

# --- Where it shows up ---
desktop: no
# desktop: yes = icon on the desktop
folder: experience
# folder = id of the folder file it appears in
open: no
# open: yes = window is open when the page loads
x: 40
y: 20
# x / y = starting position, as % of the desktop
width: 300
# width = window width in pixels

# --- Look ---
icon: doc
# icon = doc, folder, star, mail, trash, game, vr, chart,
#        cube, link, clock, cal, meter, slides, feed, puzzle, video
image: assets/img/my-thing.jpg
height: 140
# height = image height in pixels
image-pop: 40
image-size: 330
image-x: 68
image-y: 43
# Optional, for cut-out pictures (transparent PNG) that pop out of the frame:
#   image-pop  = px the picture may rise above the frame
#   image-size = px wide the picture is drawn
#   image-x    = where the picture's center sits, % from the left
#   image-y    = which point of the picture (% from its top) lines up with
#                the frame's bottom edge. E.g. 43 = her waist in two-robots.jpg
# Leave all four out for a normal picture that fills the frame.
caption: Text shown under the photo when it's clicked
# caption = info for the photo viewer (defaults to the window's text)
slideshow: no
# slideshow: no = leave this file's image out of the Slide Show gadget
# (every file's image is in the slide show unless it says no)
video: assets/TRU/my-clip.mp4
# video = an .mp4 in the site OR a YouTube link (keep files under 100 MB)
video-height: 200
# video-height = player height in pixels (default 170, 200 for type: video)
poster: assets/TRU/my-clip.jpg
# poster = picture shown before the video plays (files only)
loop: no
# loop: yes = replay when it ends (files only)
max-height: 300
# max-height = content taller than this many px scrolls (with a scrollbar)
big-title: no
# big-title: yes = large heading (like welcome.txt)
ram: 6
# ram = memory this window uses, in MB (default 12 with a video, 9 with an image, 6 otherwise)

# --- Calendar & daily log ---
date: 2026-11-29
# date = puts this file on the calendar gadget (YEAR-MONTH-DAY).
#        Several dates: 2026-11-29, 2026-12-05
sort: newest
# sort = for folders: newest | oldest orders the files inside by their date

# --- Extras ---
tags: Godot, Go, XR
buttons: Experience = #experience, GitHub = https://github.com/Sir-Dags
# buttons: "Label = target". #id opens a window; anything else is a web link
status: left text | right text
# status = bottom bar; separate sections with |
url: https://example.com
# url = where a "link" file goes (link files have no window)
stats: 3 = bags of trash, 4.5 = miles walked
# stats = big number boxes, for type: stats
---
Everything below the second --- line is the window's text.

Leave a blank line between paragraphs.
Press Enter once for a new line.
You can use **bold**, *italics* and [links](https://example.com).
A link to #welcome opens that window.

Put text between two lines of three backticks to keep its spaces exactly.
Add a number after the first three backticks (like 85) to make the box
scroll past that many pixels (about 20px per line):
```
Event one     - 11/10/26 19:00
Event two     - 11/22/26 10:30
```

### A smaller heading

- bullet points
- like this

tags: a line starting with "tags:" becomes tag chips, like Python, Go
