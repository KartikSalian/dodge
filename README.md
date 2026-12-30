![Dodge](images/banner.png)

# Dodge

A browser for Windows with separate Spaces for each part of your life, a job tracker that fills itself in, and a room of its own for your AI.

![The start page shows your next interview](images/start.jpg)

## What it does

- **Spaces.** Work, job hunt and private life apart, each with its own tabs, logins, notes and colour.
- **Quick bar.** Ctrl+Space finds a tab or bookmark, opens a site or runs a command.
- **Job tracker.** Notices when you apply on LinkedIn or Indeed, spots the interview in the email you open, reminds you and joins the call. Off until you allow it, site by site.
- **AI Space.** A separate window without your logins that Claude or another AI can use while you watch. It asks before it buys, sends or deletes, and cannot reach passwords, files or your home network.
- **Light.** Tabs you leave go to sleep and give their memory back.
- **Also**: split view, reader, focus timer, rules per site, import from Chrome, Edge, Brave, Opera and Vivaldi.

![The job tracker](images/jobs.jpg)

![The quick bar](images/quick-bar.jpg)

## Six looks, dark and light

![Six themes](images/themes.jpg)

## Your data

It stays on your PC. Dodge has no account and no server. Before anything is read, imported or tracked, it says what and asks.

## How it is built

- The interface is a **Firefox extension** in plain JavaScript, without a framework.
- **Dodge.exe** is a small **Rust** program: it installs and updates itself, starts the browser, and speaks the Model Context Protocol and WebDriver BiDi for the AI Space.
- The rules for the AI are enforced in that program and in the browser's network layer, outside the page and outside the AI.
- Automated tests cover the logic in JavaScript and Rust; the main flows are checked in a real browser.

## Status

An early version. It still needs Firefox on the PC; a version with its own engine is in the works. The source code is private. For a closer look, for example for an application, write to me through [my profile](https://github.com/KartikSalian).

© 2026 Kartik Salian. All rights reserved. See [LICENSE.md](LICENSE.md). Not connected with Mozilla, or with the car brand of the same name.
