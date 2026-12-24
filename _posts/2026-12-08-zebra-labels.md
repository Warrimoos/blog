---
title: "Zebra Labels prints without a driver"
subtitle: "How an old thermal printer ended up with a new app on Mac, Windows and Android"
date: 2026-12-08
categories: [Engineering]
tags: [zebra-labels, rust, printing]
---

Zebra's thermal printers last for a very long time, and the software around them does not always keep up. I had an LP2844, one of the older models, and I wanted to print labels from it without hunting for a driver first.

Zebra Labels talks to the printer directly. A thermal printer is a standard USB device that accepts plain commands, so the app can open the connection and send the label itself, with no driver and no print queue. For a printer on the network it sends the same data over WiFi, which is how the Android version prints.

## Two printer languages

The LP2844 ignored the first language I tried. Newer Zebra printers use a language called ZPL, and this one is old enough to speak only its predecessor, EPL. It does not report an error when it receives the wrong one, and simply sits there. The app now reads the description each printer gives of itself over USB and chooses the language from that.

Supporting both was easier than it sounds because of how the labels are drawn. The app does not use the fonts and layout commands built into the printer. It draws the whole label as a black and white image at the printer's own resolution, eight dots to the millimetre, and sends that image as one graphic, so only the last step differs between the two languages.

It also means the preview on screen is the same image that goes to the printer. If a long street name shrinks to fit in the preview, it will shrink by the same amount on the label.

## What it prints

There are templates for quick text, addresses, parcels, pet medication, QR codes, barcodes, logos and round stickers. The dispensing template needs the most care with placement, because those rolls arrive with warnings already printed on them and only a strip in the middle is free. Each roll in the app carries a description of its own printable area, and an automated test draws every template on every roll and fails if anything lands on the pre-printed part or crosses a cut line.

The core is written in Rust and the window around it uses Tauri, which keeps the installer to a few megabytes. It is in use here on Mac, Windows and Android, and it is listed with the other tools on the [apps page](https://warrimoo.net/#workshop).
