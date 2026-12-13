# Tabstead privacy policy

_Last updated: 2026-12-10_

Tabstead is a personal tab manager for Firefox. It does not collect, transmit or sell any data, and the developer runs no server that Tabstead talks to.

## What Tabstead stores, and where

Everything Tabstead knows (your spaces, saved layouts, tab titles and addresses, notes, tasks, resources and settings) is stored **on your computer**, in Firefox's local extension storage. It is never sent to the developer.

## Optional sync (your own storage only)

Sync is off until you turn it on. If you do, you choose where your data goes, and only you control it:

- **GitHub:** Tabstead writes your spaces as files to a GitHub repository you name, using a personal access token you create. Requests go to `api.github.com`, and the files are in your account.
- **A self-hosted server:** you enter the address and token of a Tabstead sync server that you run yourself. Requests go only to that address.

The sync token is kept in local extension storage on your computer, is never included in exports, and is never sent anywhere except to the GitHub or server address you set. You can optionally turn on end-to-end encryption with a passphrase, so the stored files are unreadable to GitHub or the server host. The developer cannot see your repository, server, token or passphrase.

## Reporting a bug

"Report a bug / contact the developer" opens a GitHub issue form in a new tab, with your Tabstead version, browser, operating system and kind of sync (off, GitHub or self-hosted) filled in. No tokens, addresses or tab data are included. Nothing is sent unless you submit that form on GitHub, where it is then public. Please do not include tokens or private addresses.

## Permissions

Tabstead asks Firefox for access to tabs, tab groups, sessions, storage, alarms, menus and containers only to show, hide, group, save and restore your tabs. It needs access to a sync address only if you configure sync, and it asks you at that moment. It has no analytics, advertising, tracking or remote code.

## Contact

Tabstead is made by PaperFork Development. Open an issue at https://github.com/bbright20/tabstead-feedback/issues.
