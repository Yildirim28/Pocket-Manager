# Pocket Manager

Pocket Manager is a free expense tracker for the web and Android. Log everyday purchases and utility bills, divide shared costs, and see how much of your monthly budget is left. No bank connection is needed.

**[Open Pocket Manager on the web](https://pocket-mngr28.vercel.app/)** | **[Download the Android APK](https://github.com/Yildirim28/Pocket-Manager/releases/download/android-v1.0.1/Pocket-Manager-1.0.1-2-debug.apk)** | [Android release notes](https://github.com/Yildirim28/Pocket-Manager/releases/tag/android-v1.0.1)

## Get Started

**Web:** Open the main site on [Vercel](https://pocket-mngr28.vercel.app/) and sign in with email and password or Google. A [GitHub Pages mirror](https://yildirim28.github.io/Pocket-Manager/) is also available.

**Android:** The current APK is **version 1.0.1, build 2**, a signed debug test build for **Android 7.0 and newer**. It includes the fix for overlapping icons in sign-in and search fields. It installs as a standalone app, not a browser shortcut.

1. Download the `.apk` using the link above or from **Assets** on the [Android release page](https://github.com/Yildirim28/Pocket-Manager/releases/tag/android-v1.0.1). The source code ZIP is not the installer.
2. Open the downloaded file on your phone and tap **Install**. Android may ask you to allow installation from the app that opened the file.
3. Launch **Pocket Manager** from your app drawer. If you choose Google sign-in, a browser tab opens to select your Google account and then returns you to the app.

The APK does not require Google Play or browser setup. It is published as a test release; a future APK signed with a different key cannot update it in place. Find future downloads under [GitHub Releases](https://github.com/Yildirim28/Pocket-Manager/releases).

## Features

- **Quick expense entry:** Log one expense or submit several at once. Track Wi-Fi, gas, electricity, and other utility bills separately.
- **Shared costs:** Save the people you split expenses with, then divide a bill equally or enter individual contributions.
- **Monthly budgets and charts:** Set a spending target, see what remains, and compare spending across categories and months.
- **History and Archive:** Search transactions, filter by month, person, or category, and expand a past month to see its spending and individual expenses.
- **Recoverable deletions:** Move expenses to Trash, restore them later, or delete them permanently. Trashed expenses are excluded from spending totals.
- **Downloadable reports:** Generate monthly or full-archive PDFs from Archive. Export expenses as CSV or a spending summary as PNG from Settings.

## Sync Across Devices

The website and Android app use the same Supabase backend. Sign in with the same account on each device to see the same expenses. For example, add an expense on your phone, then open or refresh **History** on the website to see it. Screens that are already open do not update in real time.

The Android app bundles its interface, but sign-in and access to expense data require internet. Pocket Manager does not queue offline expenses for later upload.

## Project Structure

The website uses HTML, Tailwind CSS, vanilla JavaScript, and Lucide icons. Supabase handles authentication and stores expenses in PostgreSQL. The Android download packages Pocket Manager with Capacitor and is distributed separately as a GitHub release asset.

| File or folder | Purpose |
| --- | --- |
| [`app.html`](app.html) | Dashboard, transaction entry, and budget tools |
| [`history.html`](history.html), [`archive.html`](archive.html) | Searchable history, month-by-month details, reports, and Trash |
| [`settings.html`](settings.html) | Account settings, appearance, CSV and PNG exports |
| [`js/`](js/), [`css/theme.css`](css/theme.css) | App logic and shared design |
| [`schema.sql`](schema.sql) | Database tables and row-level security policies for account data |
| [`manifest.json`](manifest.json), [`sw.js`](sw.js) | Web app manifest and service worker |

## Feedback

Use [Feedback](https://pocket-mngr28.vercel.app/feedback.html) to share a suggestion or report a bug, or [Contact](https://pocket-mngr28.vercel.app/contact.html) to reach the maintainer directly.
