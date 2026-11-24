# Screens

> **Design preview.** These are mockups of the new CouchTomato interface, being built page by page. **Today the app only has the ⟲ Classic look** (the original CouchPotato design). Everything else on this page is the agreed design that is on its way.

Every page will have a view switch in its top-right corner (for example *Hero · Poster · ⟲ Classic*). The choice is remembered, and the default for each page is set in **Settings → Screens**. Classic stays available on every page for anyone who prefers it.

Each section shows the page in its default view, then dark mode and phone width. The other views are under **Other views**.

## Contents

1. [Movie details](#1-movie-details)
2. [Activity](#2-activity)
3. [Calendar](#3-calendar)
4. [News & Restart](#4-news--restart)
5. [Settings → Screens](#5-settings--screens)
6. [Home](#6-home)
7. [Wanted](#7-wanted)
8. [Manage](#8-manage)
9. [Snatched & Available](#9-snatched--available)
10. [Add a movie](#10-add-a-movie)
11. [Search results](#11-search-results)
12. [Settings](#12-settings)
13. [Logs](#13-logs)
14. [Setup wizard](#14-setup-wizard)
15. [Sign in](#15-sign-in)
16. [Notifications](#16-notifications)

## 1. Movie details

Everything about one movie: where it is (Wanted → Snatched → Download → In library, each step filling live), the releases found, subtitles, trailer, quality and category.

**Default: Poster view, full backdrop.** Poster and facts on the left; on the right where the movie is (Wanted → Snatched → Downloading → In library), then releases as cards and, under them, Subtitles.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-poster-full.png" alt="Movie details — Poster view, full backdrop">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-default-dark.png" alt="Movie details — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-default-phone.png" alt="Movie details — phone" width="22%">

<details><summary>Other views (8)</summary>

**Poster view, small backdrop**

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-poster-small.png" alt="Movie details — Poster view, small backdrop">

**Poster view, no backdrop**

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-poster-none.png" alt="Movie details — Poster view, no backdrop">

**Hero view, full backdrop** — Radarr / Jellyseerr style: big backdrop, poster and facts on top, then tabs for Releases, Subtitles, History, Files.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-hero-full.png" alt="Movie details — Hero view, full backdrop">

**Hero view, small backdrop**

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-hero-small.png" alt="Movie details — Hero view, small backdrop">

**Hero view, no backdrop**

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-hero-none.png" alt="Movie details — Hero view, no backdrop">

**⟲ Classic view** — The old CouchPotato movie overlay, as the app is today: title (with the alternative-titles ▾), red text links IMDB · Refresh · Delete · quality profile ▾, plot and genres, the "watch ▶ trailer" band (click it: the trailer plays in the band, as today), the Releases table (Release name, Status, Quality, Size, Age, Score, Provider; info / download / ignore icons, "download the same release again / an

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-classic.png" alt="Movie details — ⟲ Classic view">

**▶ Trailer pop-up**

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-trailer.png" alt="Movie details — ▶ Trailer pop-up">

**⋯ menu (Change title, Refresh info, IMDb, Remove)**

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/01-movie-details-more-menu.png" alt="Movie details — ⋯ menu (Change title, Refresh info, IMDb, Remove)">

</details>

## 2. Activity

What is downloading right now, with progress, time left and anything that is stuck. **New page.**

**Default: Table view.** Tabs Queue / Blocked; one row per download with progress, time left and what is wrong. Dense, everything at a glance.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/02-activity-table.png" alt="Activity — Table view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/02-activity-default-dark.png" alt="Activity — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/02-activity-default-phone.png" alt="Activity — phone" width="22%">

<details><summary>Other views (1)</summary>

**Cards view** — One card per download with poster and the step chain; problems float to the top with a plain-words fix button. Friendlier, less dense.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/02-activity-cards.png" alt="Activity — Cards view">

</details>

## 3. Calendar

Upcoming release dates (cinema, digital, Blu-ray) for the movies you want. **New page.**

**Default: Month view.** A month calendar with a coloured chip per release date: cinema, digital, Blu-ray, and green once it is in your library. On a phone it becomes a week.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/03-calendar-month.png" alt="Calendar — Month view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/03-calendar-default-dark.png" alt="Calendar — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/03-calendar-default-phone.png" alt="Calendar — phone" width="22%">

<details><summary>Other views (1)</summary>

**List view** — A list grouped by week, a poster per movie and a plain sentence ("Digital in 3 days"). Same data as the month view, easier on a phone, no empty boxes.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/03-calendar-list.png" alt="Calendar — List view">

</details>

## 4. News & Restart

What changed in each release, pulled from GitHub Releases, and a Restart button. **New.**

**Default: News on Home.** A slim "What’s new in v4.0.70" banner at the top of Home (dismissable, links to the full notes). Restart lives under the ⚙ menu, with a confirm.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/04-news-restart-home.png" alt="News & Restart — News on Home">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/04-news-restart-default-dark.png" alt="News & Restart — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/04-news-restart-default-phone.png" alt="News & Restart — phone" width="22%">

<details><summary>Other views (1)</summary>

**News in Settings → About** — News is a list of releases with NEW/FIX lines (from GitHub Releases) in Settings → About; a Restart button sits in the Settings header and shows progress inline. Discord icon in the menu footer.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/04-news-restart-about.png" alt="News & Restart — News in Settings → About">

</details>

## 5. Settings → Screens

Where the default view of every page is chosen. Saved on the server, so every browser and phone opens the same way. **New tab in Settings.**

**Default: Settings → Screens.** Where the default view of every page is chosen.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/05-settings-screens-view.png" alt="Settings → Screens — Settings → Screens">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/05-settings-screens-default-dark.png" alt="Settings → Screens — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/05-settings-screens-default-phone.png" alt="Settings → Screens — phone" width="22%">

## 6. Home

**What it does today**: Snatched & Available, Search & add bar, Available soon, Still not available, Suggestions (Add / Already seen / Ignore), charts from TMDB / Blu-ray.com / IMDb (Add / Hide, See source). The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/06-home-classic.png" alt="Home — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/06-home-default-dark.png" alt="Home — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/06-home-default-phone.png" alt="Home — phone" width="22%">

<details><summary>Other views (2)</summary>

**Sections view** — Today's Home, same order, tidied: each section is a row of posters with a "See all" link. Nothing added or removed.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/06-home-sections.png" alt="Home — Sections view">

**Dashboard view** — Counts on top (click one to open that list), then the same sections as compact lists. Good for a quick "what is going on".

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/06-home-dashboard.png" alt="Home — Dashboard view">

</details>

## 7. Wanted

**What it does today**: Search all wanted, Manual folder scan, search box, A–Z filter, Posters ↔ List view, select several → Change quality / Refresh / Delete, per movie: IMDB, Refresh, Delete, quality badge. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/07-wanted-classic.png" alt="Wanted — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/07-wanted-default-dark.png" alt="Wanted — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/07-wanted-default-phone.png" alt="Wanted — phone" width="22%">

<details><summary>Other views (2)</summary>

**Posters view** — Poster grid. Tick posters to mass-edit; the black bar appears only while something is ticked. Status chips are NEW (today there is only the search box and A–Z).

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/07-wanted-posters.png" alt="Wanted — Posters view">

**List view** — One line per movie: quality, status, when it was added, last searched. Dense, sortable columns.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/07-wanted-list.png" alt="Wanted — List view">

</details>

## 8. Manage

**What it does today**: Full library refresh, Quick library scan, search box, A–Z, Posters ↔ List, select several → Change quality / Refresh / Delete, empty-state link to Settings → Manage. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/08-manage-classic.png" alt="Manage — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/08-manage-default-dark.png" alt="Manage — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/08-manage-default-phone.png" alt="Manage — phone" width="22%">

<details><summary>Other views (2)</summary>

**Posters view** — Your library as a poster grid, quality on each. A scan shows its progress in a strip instead of a hidden log line.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/08-manage-posters.png" alt="Manage — Posters view">

**List view** — One line per file: quality, size, folder. Handy for finding low-quality copies to upgrade.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/08-manage-list.png" alt="Manage — List view">

</details>

## 9. Snatched & Available

**What it does today** (a Home section + each movie's release list): release name, status, quality, size, age, score, provider, Download again, Ignore release. No "Mark as done" button anywhere: today it deletes the movie. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/09-snatched-available-classic.png" alt="Snatched & Available — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/09-snatched-available-default-dark.png" alt="Snatched & Available — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/09-snatched-available-default-phone.png" alt="Snatched & Available — phone" width="22%">

<details><summary>Other views (2)</summary>

**Cards view** — One card per snatched release with progress from Transmission and plain buttons. Problems (stuck, can't import) go to the top.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/09-snatched-available-cards.png" alt="Snatched & Available — Cards view">

**Table view** — Today's release-table columns (Status, Quality, Size, Age, Score, Provider), one row per snatched release.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/09-snatched-available-table.png" alt="Snatched & Available — Table view">

</details>

## 10. Add a movie

**What it does today**: search box (Home + 🔍 in the menu footer), results with poster/year, "Already in wanted list: ", "Already in library", quality profile + category pickers, Add, IMDB link, also the browser bookmarklet/extension. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/10-add-a-movie-classic.png" alt="Add a movie — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/10-add-a-movie-default-dark.png" alt="Add a movie — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/10-add-a-movie-default-phone.png" alt="Add a movie — phone" width="22%">

<details><summary>Other views (2)</summary>

**Dropdown results** — Type, results drop down under the box; picking one opens the quality and category pickers inline.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/10-add-a-movie-dropdown.png" alt="Add a movie — Dropdown results">

**Full-page results** — Results as a poster grid on their own page, so you can see more at once. One click to add with your default quality.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/10-add-a-movie-full-page.png" alt="Add a movie — Full-page results">

</details>

## 11. Search results

All the results for a search, opened by "View all results ›" under the search box, with the same Add, quality and category pickers and IMDB link as the dropdown. **New page.**

**Default: Posters view.** Every result as a poster card. Already-added movies say so on the poster and offer Open instead of Add. “+ Add ▾” opens that card’s own quality and category pickers; each card also has an IMDB link.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/11-search-results-posters.png" alt="Search results — Posters view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/11-search-results-default-dark.png" alt="Search results — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/11-search-results-default-phone.png" alt="Search results — phone" width="22%">

<details><summary>Other views (2)</summary>

**List view** — One row per result with a bigger poster thumb, the plot line and rating, and the pickers + Add on the right (under the text on a phone). Easier to tell two "Dune"s apart.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/11-search-results-list.png" alt="Search results — List view">

**⟲ Classic view** — The old CouchPotato look (today there is no results page, so this is how one would look in the old style). Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/11-search-results-classic.png" alt="Search results — ⟲ Classic view">

</details>

## 12. Settings

**What it does today**: tabs General, Searcher (providers, quality profiles, categories), Downloaders, Renamer, Notifications, Automation, Manage, Display, About; "Show advanced settings"; Test buttons on each service; folder browser. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/12-settings-classic.png" alt="Settings — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/12-settings-default-dark.png" alt="Settings — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/12-settings-default-phone.png" alt="Settings — phone" width="22%">

<details><summary>Other views (2)</summary>

**Tabs view** — Section list on the left, the form on the right. Same sections and fields as today; each service gets an on/off switch and a Test button in its header.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/12-settings-tabs.png" alt="Settings — Tabs view">

**Overview** — A first page of cards: each section with what is switched on and a warning if something needs attention. Click a card to open today's form.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/12-settings-overview.png" alt="Settings — Overview">

</details>

## 13. Logs

**What it does today** (⚙ → Logs): Show all / Errors / Info / Debug, older log files by number, Clear, "Report a bug" (copies the error to GitHub with secrets removed). The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/13-logs-classic.png" alt="Logs — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/13-logs-default-dark.png" alt="Logs — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/13-logs-default-phone.png" alt="Logs — phone" width="22%">

<details><summary>Other views (2)</summary>

**Lines view** — The raw log, newest first, colour by level. Same filters and buttons as today.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/13-logs-lines.png" alt="Logs — Lines view">

**Problems view** — Errors grouped by what broke, with a count and a plain-words line. "Show lines" opens the raw lines. Faster to see what needs fixing.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/13-logs-problems.png" alt="Logs — Problems view">

</details>

## 14. Setup wizard

**What it does today**: Welcome → General (username, password, port) → Downloaders → Providers → Renamer → Automation → Finish. One view only. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/14-setup-wizard-classic.png" alt="Setup wizard — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/14-setup-wizard-default-dark.png" alt="Setup wizard — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/14-setup-wizard-default-phone.png" alt="Setup wizard — phone" width="22%">

<details><summary>Other views (1)</summary>

**New wizard** — Shown once on a fresh install. A step bar on top instead of today's long scrolling page; Back / Next at the bottom.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/14-setup-wizard-new.png" alt="Setup wizard — New wizard">

</details>

## 15. Sign in

**What it does today**: username, password, Remember me. One view only. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/15-sign-in-classic.png" alt="Sign in — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/15-sign-in-default-dark.png" alt="Sign in — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/15-sign-in-default-phone.png" alt="Sign in — phone" width="22%">

<details><summary>Other views (1)</summary>

**New sign-in** — Only shown when a username/password is set. Logo, two fields, remember me.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/15-sign-in-new.png" alt="Sign in — New sign-in">

</details>

## 16. Notifications

**What it does today** (💬 in the menu footer): live list of messages, unread count badge, mark all read. The new views keep every one of these.

**Default: ⟲ Classic view.** The old CouchPotato look, as the app is today. Same features; for anyone who prefers it.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/16-notifications-classic.png" alt="Notifications — ⟲ Classic view">

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/16-notifications-default-dark.png" alt="Notifications — dark" width="75%"> <img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/16-notifications-default-phone.png" alt="Notifications — phone" width="22%">

<details><summary>Other views (1)</summary>

**New notifications panel** — Opens from 💬; unread in bold with a red dot; each one links to the movie. "See all" opens History.

<img src="https://raw.githubusercontent.com/wiki/CouchTomatoes/CouchTomatoServer/images/screens/16-notifications-new.png" alt="Notifications — New notifications panel">

</details>
