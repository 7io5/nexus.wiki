# Nexus

Nexus is a userscript for [octane.wtf](https://octane.wtf). It runs inside your browser through a userscript manager like Tampermonkey or Violentmonkey, loads automatically when you open Octane, and adds its own UI and behavior on top of the site without touching anything on Octane's servers.

The project is fully open source. Every line of code that runs on your machine is in this repository, so you can read through it, verify what it does, and check exactly which requests it makes. There is no server, no backend, no telemetry, no analytics, and no data collection. Your account, your session, and your activity do not leave your device because of Nexus.

## How it loads

When you open any page on octane.wtf, the script starts running before the page finishes rendering. It waits for the site to finish building its own layout the sidebar, the header, the main content, and any embedded frames and then attaches itself to the parts of the page it needs. Depending on which features you have turned on, this can take a few seconds. During that window you may see the page render normally and then a small button or panel appear afterward. Please wait for it to finish before you interact with it.

If the site ever stops working, hangs while loading, freezes while scrolling, or shows a **"Page isn't responding"** error, contact me as soon as possible. Details help a lot: what page you were on, what you clicked, and roughly when the problem started. It could be caused by the script, and knowing where it broke makes it possible to fix.

## What it can do

Nexus is built as a set of independent pieces that you can turn on or off from the Octane account settings page. Some of them live in the sidebar, some float on the page, and some only appear on certain pages. You do not have to enable everything you can pick only the ones you want.

The pieces currently available include a button in the sidebar that opens a background panel, a floating button in the bottom-right corner that changes images on the site, and a tab that appears inside the develop page. Each one is documented in its own page on this wiki, along with what it does, where it appears, how to turn it off, and any settings it has.

Because Nexus is under active development, features are added, removed, and reworked over time. The wiki pages track the current state of the script; anything older or contradictory is out of date.

## Information and privacy

Nexus is 100% open source and runs entirely in your browser. It does not use a server or backend. It does not collect telemetry or analytics. It does not send your account details, your session tokens, or your activity to any third party. The script talks to Octane (and, when a feature explicitly requires it, to the sites that feature is designed to work with), and nothing else.

You can review the source code at any time to see exactly how it works and what it does. The features may still contain bugs, so please report any problem you run into.

## Official group

Updates, changelogs, and announcements are posted in the official group on Octane. If you want to be notified when Nexus changes, join it.

[Nexus - Octane Extension](https://octane.wtf/groups/548/Nexus-Octane-Extension)

## Report issues

If something breaks, misbehaves, or looks wrong, open an issue on the repository at [github.com/7io5/nexus/issues/new](https://github.com/7io5/nexus/issues/new). Include the page you were on, what you were doing, and any error text you saw. Screenshots help too. The more detail you give, the faster it can be tracked down and fixed.