---
title: "Doc Scanner and the four places a scan can go"
subtitle: "An Android app that turns a photo of a page into an A4 PDF and files it"
date: 2026-12-06
categories: [Engineering]
tags: [doc-scanner, android, pdf]
---

Scanning a page with a phone is mostly a solved problem, and Google's ML Kit does the hard part of it in Doc Scanner. It finds the edges of the page, squares up the angle and cleans the image, and it can remove a stain or a stray thumb from the corner of the shot. What I wanted to fix was everything that happens after the photo is taken.

Different scans belong in different places. A receipt may need to be emailed, a form may belong in a OneDrive folder, and a whiteboard photo is most useful in OneNote. With a general scanning app that can mean sharing the same file again for each destination.

In Doc Scanner the destinations are tick boxes on one screen. Email, a folder on the phone, OneDrive and OneNote can be ticked in any combination, and one tap on Export sends the scan to all of them. The regular recipients are saved with a default subject and message, so the email is already written when the scan is finished.

![The Doc Scanner send screen with the export destinations listed](https://warrimoo.net/assets/img/doc-scanner/screen-send.webp){: width="280" loading="lazy"}

If the destinations rarely change, automatic export skips the send screen altogether and the scan goes straight to whatever was ticked last. A scan can go out as a single PDF with all of its pages or as separate JPEG images, and there is a compress option for when the file needs to be small.

Each scan is named with a prefix you choose followed by the date and time, which means a folder of them sorts itself and can still be searched a year later.

The app has three screens, so I wrote the front end in plain TypeScript and left the frameworks out of it. Capacitor wraps it for Android, and Microsoft Graph handles OneDrive and OneNote through a single sign-in. One quirk for anyone building something similar is that the ML Kit scanner does not run on an emulator, so every test of the camera has to be done on a real phone with a real piece of paper.

It is installed directly on the phones that use it and is not in an app store. The [Doc Scanner page](https://warrimoo.net/apps/doc-scanner.html) has the rest of the screenshots.
