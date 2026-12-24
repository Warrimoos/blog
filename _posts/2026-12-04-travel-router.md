---
title: "Travel Router, a phone page for hotel WiFi"
subtitle: "A control page that lives on a pocket router and handles the jobs that come up while travelling"
date: 2026-12-04
categories: [Engineering]
tags: [travel-router, wifi, travel]
---

A travel router is a small box that joins the hotel WiFi once, so that the phone, the laptop and the tablet can all connect to it instead of each logging in separately. Mine is a GL.iNet Mango, a small and inexpensive model. The awkward part is its admin panel, which is laid out for someone at a desk with a laptop and has far more in it than anyone needs in a hotel corridor.

Travel Router is a single web page that replaces the panel for the handful of jobs that come up on the road. It is stored on the router and opened from a phone browser, and it scans for the hotel network, joins it, and remembers the password for next time.

![The Travel Router page showing the status of the connection and the list of WiFi networks to join](https://warrimoo.net/assets/img/travel-router/screen-join.webp){: width="280" loading="lazy"}

## The login page problem

Most hotels put a login page between you and the internet, and a router with a VPN running will usually stop that page from loading. The page has a hotel login helper that pauses the VPN and the encrypted DNS, opens the venue's login page, and turns both back on once you are through. For hotels that allow one device per room, the router can also borrow the address of the phone that has already logged in.

It is also easy to forget to open the page in the first place. Phones test their connection by requesting a known address, so while the router is offline it now answers that request itself, and the phone shows the same "Sign in" prompt that it would show for the hotel. Tapping the prompt opens the control page.

## When the VPN stops working

A VPN can look connected while no traffic is getting through it. A script on the router checks every two minutes, and after two failures in a row it tests the hotel WiFi directly to work out which of the two is at fault. If the hotel connection is fine it moves to the next saved VPN server, and if the hotel login has expired it leaves everything alone and puts a note on the page saying so. The second case matters because switching servers does nothing to help when the hotel is the one that has cut you off.

The page is one HTML file with no outside libraries, since it has to load in a place that does not have internet yet. It works with one model of router and I have not tried to make it more general than that. There are more screenshots on the [Travel Router page](https://warrimoo.net/apps/travel-router.html).
