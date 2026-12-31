![Dodge](images/banner.png)

# Dodge

A browser for Windows with separate Spaces for each part of your life, a job tracker that fills itself in, and a room of its own for your AI.

**[Download Dodge for Windows](https://github.com/KartikSalian/dodge/releases/latest/download/Dodge.Setup.exe)** (about 100 MB, Windows 10 or 11, 64-bit)

It needs nothing else, and no administrator. Windows does not know Dodge yet and warns you: choose *More info*, then *Run anyway*.

![The start page shows your next interview](images/start.jpg)

## What it does

- **Spaces.** Work, job hunt and private life apart, each with its own tabs, logins, notes and colour.
- **Quick bar.** Ctrl+Space finds a tab or bookmark, opens a site or runs a command.
- **Job tracker.** Notices when you apply on LinkedIn or Indeed, spots the interview in the email you open, reminds you and joins the call. Off until you allow it, site by site.
- **AI Space.** A separate window without your logins that Claude or another AI can use while you watch. It asks before it buys, sends or deletes, and cannot reach passwords, files or your home network.
- **Ad blocker.** Built in and on from the start: ads and trackers are stopped before they load, on YouTube too. One switch turns it off for a site. It can also jump over sponsors, and over the talking in music videos, where viewers have marked them (with data from [SponsorBlock](https://sponsor.ajay.app)).
- **No to cookie pop-ups.** Dodge presses “reject” for you, never “accept”, and you can turn it off for one site.
- **Small things.** The volume of each tab from 0 to 300%, YouTube without Shorts, what each tab costs in RAM when you point at it, and a count of what Dodge has saved you.
- **Light.** Tabs you leave go to sleep and give their memory back.
- **Also**: split view, reader, focus timer, rules per site, import from Chrome, Edge, Brave, Opera and Vivaldi.

![The job tracker](images/jobs.jpg)

![The quick bar](images/quick-bar.jpg)

## Looks, dark and light

![Themes](images/themes.jpg)

## Your data

It stays on your PC. Dodge has no account and no server of its own. Before anything is read, imported or tracked, it says what and asks.

Three things it asks for by itself: this page, for a newer Dodge, a few times a day; easylist.to, for the ad blocker's lists, every few days; and Google Safe Browsing, for its list of dangerous websites. When a page you open looks like one on that list, part of a scrambled form of its address goes to Google to make sure. That protection is not perfect: it can miss a dangerous site, or warn about a safe one.

The ad blocker works on your PC and tells nobody which pages you open. YouTube changes often, so an ad can slip through there until the next update.

Skipping parts of YouTube videos is off until you switch it on. Then Dodge asks SponsorBlock about each video, with four characters of its scrambled name, so it cannot tell which video it is.

## Updates

Dodge keeps itself up to date. It fetches a newer version in the background, checks its signature, and uses it from the next start. If a new version does not start, the one before comes back.

## How it is built

- The engine is **Mozilla's open source code** (Gecko, from Firefox), built with Dodge's name. The source and every change: [dodge-engine](https://github.com/KartikSalian/dodge-engine).
- The interface is an **extension** in plain JavaScript, without a framework, and a small part inside the engine.
- **Dodge.exe** is a small **Rust** program: it installs and updates Dodge, opens the browser, and speaks the Model Context Protocol and WebDriver BiDi for the AI Space.
- The rules for the AI are enforced in that program and in the browser's network layer, outside the page and outside the AI.
- Every version is set up, used, updated and broken on purpose on a clean Windows before it comes out.

## Status

An early version, made by one person. Use it to try it out, not for banking or as the only place for your passwords. The source code of Dodge's own part is private; for a closer look, for example for an application, write to me through [my profile](https://github.com/KartikSalian).

© 2026 Kartik Salian. All rights reserved. See [LICENSE.md](LICENSE.md). Not connected with Mozilla, or with the car brand of the same name.
