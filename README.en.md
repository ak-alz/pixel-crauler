<div align="center">

# Pixel Crawler

**A free desktop app for technical SEO audits on Windows, macOS and Linux**

[![Latest release](https://img.shields.io/github/v/release/ak-alz/pixel-crauler?label=release&color=3d8b1a)](https://github.com/ak-alz/pixel-crauler/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ak-alz/pixel-crauler/total?label=downloads&color=3d8b1a&cacheSeconds=3600)](https://github.com/ak-alz/pixel-crauler/releases)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
![macOS 11+](https://img.shields.io/badge/macOS-11%2B%20Apple%20Silicon-555555)
![Linux x86-64](https://img.shields.io/badge/Linux-x86--64-555555)
![English and Russian](https://img.shields.io/badge/language-en%20%7C%20ru-e32d35)

[**Download**](https://tools.pixelplus.ru/crawler/) · [Program page](https://tools.pixelplus.ru/crawler/) · [What's new](https://github.com/ak-alz/pixel-crauler/releases) · [Report a problem](https://github.com/ak-alz/pixel-crauler/issues) · [Русский](README.md)

![Crawl results and SEO report](docs/screenshots/en-main.png)

</div>

Pixel Crawler crawls a website the way a search engine bot does and shows what holds it back: broken links, redirects, duplicates, meta tag errors, pages missing from the sitemap, slow pages and more. It is free, needs no sign-up and has no page limit.

## Contents

- [Features](#features)
- [Crawl modes](#what-to-crawl)
- [SEO checks](#seo-checks)
- [Screenshots](#screenshots)
- [Install and update](#install-and-update)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Command line](#command-line)
- [Where your data lives](#where-your-data-lives)
- [FAQ](#faq)

## Features

### Crawling
- **What to crawl:** a domain without or with subdomains, a site section (say, only /catalog/), a URL list or the sitemap. Sitemap pages can be added to a crawl by links.
- **Multithreaded**, with a delay between requests and limits on depth, page count and time.
- **Search engine rules:** robots.txt including Yandex Clean-param, meta robots, X-Robots-Tag, canonical, nofollow and `<base>`.
- **Pause, stop and resume**, even after the app is closed.
- **Scheduled crawls:** every day, week or month at a set time. When a crawl ends, Windows shows a notification: how many checks got better or worse since the last time. Crawls can run even while the app is closed.
- **JavaScript rendering and page screenshots** through a Chromium browser with no window: Microsoft Edge, Google Chrome, Yandex Browser, Brave or Vivaldi. Pick the browser in the settings.
- **Page speed (Core Web Vitals):** FCP, LCP, CLS, TBT, the number of requests, the page weight with resources and a 0 to 100 score by the Lighthouse method — for every page of the site, not one at a time.
- **Custom User-Agent, proxy list and HTTP Basic auth** for closed and staging sites.

### Results
- **44 columns per URL:** status code, indexability, title, description, headings, text volume, depth, links, link score, near duplicates, hreflang, structured data, size, response and load time, speed (score, FCP, LCP, CLS, TBT), spelling errors. Columns that need explaining have a "?" with a hint in the header.
- **Link score:** the internal PageRank of each page on a 1 to 100 scale shows where the site passes the most weight. 50 is the site's average page, links through redirects pass weight to the final page.
- **Site structure:** a tree of sections with page and error counts, and a graph of internal links in 2D or rotatable 3D. Dot size is link score, color is the click depth or status code, and the graph depth can be limited. The tree and the graph stay fast on sites of hundreds of thousands of pages.
- **Spelling:** page text is checked against Russian and English dictionaries with suggested fixes. Add your own terms to the ignore list.
- **Page details:** inlinks and outlinks with anchors, internal links, external links and images with alt separately, the redirect chain, markup (Open Graph, Twitter and every schema.org item with its properties and values), the page source code, hreflang, near duplicates, spelling errors, a screenshot, a Google and Yandex snippet preview and found issues.
- **A report next to the table:** crawl statistics and 123 SEO checks as a tree: groups collapse, passed checks show 0 and can be hidden with the Show passed checkbox. Click a report line to filter the matching URLs, click it again to remove the filter. The Structure tab of the panel shows the tree of site sections with a choice of levels.
- **Search, filters and column picker.** Search URLs by part of the address, exactly or by regular expression. The table is paged and stays responsive even on slow computers: columns switch instantly, 500-row pages scroll and sort with no lag, and switching tabs keeps your place and the open details.
- **Custom search and extraction:** up to 20 rules — contains, does not contain, regular expression, CSS selector, extraction by regular expression. Search the page source or the visible text: counters, phone numbers, prices, SKUs, attributes. Each rule gets its own column and filter.
- **Crawl comparison:** compare a crawl with an earlier crawl of the same site. See new and gone pages, changed status codes, indexability, title, description, H1 and canonical, new and fixed issues.

### Exports
- Results to **CSV** and **XLSX**.
- Ready reports: **broken links**, **broken images**, **all internal links**, **redirects**, **SEO issues**, **spelling errors**.
- **sitemap.xml** generation, split into files, and an **image sitemap**.
- **SEO report in HTML and PDF** for a client or colleagues: summary, all checks with example URLs, custom search and statistics.
- **Changes between crawls** to XLSX.

### Convenience
- **Per-site settings.** Change the settings of a past crawl and start again at once.
- **Light and dark themes**, or follow Windows.
- **Runs in the background:** the window goes to the tray while the crawl continues.
- **The window opens where you left it**, on the same monitor and at the same size.
- **One-click updates:** the app tells you about a new version and installs it. To check right away, open Settings → About.
- **A single copy of the app:** launching it again opens the window that is already running.
- **Built-in help (F1):** articles on columns, checks, link score, near duplicates, speed and other features. Ask a question in your own words and the help finds the right article.
- **Keyboard shortcuts** for all the main actions.
- **English and Russian interface.**
- **Optional Pixel Tools account:** sign in with your tools.pixelplus.ru e-mail and password to see your plan, balance, limits and API access. Your password is not stored. Crawling works without signing in.

## What to crawl

| Option | What it does | Use it for |
|---|---|---|
| **Domain without subdomains** | Follows links from the start page, like a search engine bot: all pages of the given domain with and without www. Subdomains (shop.site.com, m.site.com) are not crawled; links to them are external | A full site audit |
| **Domain with subdomains** | The same plus all subdomains of the given domain: for site.com, also shop.site.com, m.site.com and others | Sites with cities, a shop or a blog on subdomains |
| **Site section** | Crawls only the given section and everything below it: for `site.com/catalog/`, `/catalog/` and its pages. Links to the rest of the site are checked as external, reports cover only the section | Auditing a catalog, a blog or one section of a big site |
| **URL list** | Checks only the URLs from a list: paste it or load TXT or CSV. Links are not followed | Re-checking one or more pages after fixes, spot audits |
| **Sitemap** | Checks only the sitemap URLs. Finds the sitemap in robots.txt or at `/sitemap.xml`. Supports sitemap indexes, `.xml.gz` and text sitemaps | A quick sitemap check, large sites |

For the first three, the **"+ sitemap"** button next to the address field adds, after the links, sitemap pages that no link points to: this is how orphan pages are found.

## SEO checks

123 checks in 18 groups. Each is marked as an error, a warning or information.

| Group | Checks | What it finds |
|---|:---:|---|
| Crawling and indexing | 10 | No response, 4xx and 5xx errors, HTTP URLs, blocked by robots.txt, noindex and nofollow, conflicting directives |
| Redirects | 7 | Permanent and temporary redirects, broken redirects, chains, loops, redirects to external sites and to HTTP |
| Sitemap | 7 | Errors, redirects, noindex and canonicalised URLs in the sitemap, orphan pages, indexable pages missing from the sitemap |
| Canonical | 10 | Missing, multiple, invalid, to another URL, to an external site, to a non-indexable page, to a redirect or error, chains and loops |
| Title | 6 | Missing, empty, duplicate, multiple, too short or too long |
| Description | 6 | Missing, empty, duplicate, multiple, too short or too long |
| Keywords | 3 | Duplicate, multiple, too long |
| H1 | 7 | Missing, empty, duplicate, multiple, length, same as title |
| H2–H6 | 4 | No subheadings, empty and repeated headings, broken hierarchy |
| Content | 6 | No text, few characters or words, duplicate and near-duplicate content, low text/HTML ratio |
| Images | 13 | Broken, redirected, over HTTP, missing alt, large, non-optimal format, no width and height, no lazy loading, duplicates |
| Links | 12 | Broken internal and external links, links to redirects and non-canonical pages, pages without inlinks, deep pages |
| Performance | 3 | Large pages, slow server response, slow load |
| Page speed | 11 | LCP, FCP, TBT and CLS beyond Google thresholds, a low speed score, heavy pages, too many requests |
| Hreflang | 8 | Invalid language code, no self-reference, no return link, links to errors, redirects or non-indexable pages, no x-default, the same language twice |
| Open Graph and Twitter | 5 | No og:title, og:description, og:image, og:url, twitter:card |
| Structured data | 3 | No structured data, JSON-LD syntax errors, JSON-LD without `@type` |
| Spelling | 2 | Many misspelled words (5 or more), some misspellings |

Thresholds such as title length, page size and response time are configurable.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/en-seo.png" alt="SEO report in the dark theme"><br><sub>SEO report, dark theme</sub></td>
    <td width="50%"><img src="docs/screenshots/en-details.png" alt="Page details"><br><sub>Inlinks of a page with anchors</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/en-main.png" alt="Results and report"><br><sub>Results table with the report beside it</sub></td>
    <td width="50%"><img src="docs/screenshots/en-settings.png" alt="Crawl settings"><br><sub>Crawl settings</sub></td>
  </tr>
</table>

## Install and update

1. Download the installer from the [program page](https://tools.pixelplus.ru/crawler/), by the [direct link](https://github.com/ak-alz/pixel-crauler/releases/latest/download/Pixel.Crawler_x64-setup.exe) or pick the file on the [latest release](https://github.com/ak-alz/pixel-crauler/releases/latest) page.
2. Run the installer. No administrator rights needed: the app installs into your user profile.

**Updates.** The app looks for new versions at start, every hour and when you come back to the window. When one is out, the app offers it right away and the header shows "Update to …": it shows what is new, downloads the installer, verifies its signature and restarts the app. To check by hand, open Settings → About.

**Requirements:**
- Windows 10 or 11, 64-bit;
- Microsoft Edge WebView2, already part of Windows 11 and an up-to-date Windows 10;
- a Chromium browser (Edge, Chrome, Yandex Browser, Brave, Vivaldi), only for JavaScript rendering, screenshots, speed measurement and the PDF report.

### macOS (test version)

1. [Download the dmg](https://github.com/ak-alz/pixel-crauler/releases/latest/download/Pixel.Crawler_aarch64.dmg), open it and drag "Pixel Crawler" to the Applications folder.
2. Start the app from Applications. The build is not signed with an Apple certificate yet, so macOS will not open it the first time:
   - **macOS 15 Sequoia and later:** close the warning, open System Settings → Privacy & Security, click "Open Anyway" next to the line about "Pixel Crawler" at the bottom and confirm with your password;
   - **macOS 11–14:** right-click the app in Applications → Open → Open.
   
   You do this once; after that the app and its updates start as usual. If you prefer Terminal, `xattr -dr com.apple.quarantine "/Applications/Pixel Crawler.app"` does the same.

**Limitations on Mac:**
- Macs with Apple silicon (M1 or later) only; Intel Macs are not supported;
- macOS 11 Big Sur or later;
- JavaScript rendering, screenshots, speed measurement and the PDF report need a Chromium browser (Chrome, Edge, Yandex Browser, Brave, Vivaldi, Chromium) installed in Applications.

Updates arrive the same way as on Windows. Crawls while the app is closed are started by a macOS service (launchd); the Pixel Tools sign-in is kept in the Keychain. Command line: `/Applications/Pixel Crawler.app/Contents/MacOS/pixel-crawler-cli`.

### Linux (test version)

There are two kinds; either will do.

**AppImage** is a single file: it runs without installing on almost any distribution and updates itself.
1. [Download the AppImage](https://github.com/ak-alz/pixel-crauler/releases/latest/download/Pixel.Crawler_amd64.AppImage) and put it in the folder where it will live, such as `~/Applications`.
2. Allow it to run: turn on "Allow executing file as program" in the file properties, or run `chmod +x ~/Applications/Pixel.Crawler_amd64.AppImage`.
3. Double-click it. On the first start the app adds itself to the app menu with its icon. If you later move the file, the shortcut follows on the next start.

**The .deb package** is for Ubuntu, Debian, Linux Mint and other systems based on them. It installs into the system together with the command line tool.
1. [Download the .deb](https://github.com/ak-alz/pixel-crauler/releases/latest/download/Pixel.Crawler_amd64.deb).
2. In the folder with the file run `sudo apt install ./Pixel.Crawler_amd64.deb`, or open the file in your software center. The app appears in the app menu.

**Where it runs** (64-bit x86-64 systems only):

| System | AppImage | .deb |
|---|---|---|
| Ubuntu 22.04, 24.04, 26.04 and systems based on them (Linux Mint 21+, Pop!_OS, Zorin OS and others) | yes | yes |
| Debian 12, 13 | yes | yes |
| Fedora 42, Arch Linux, openSUSE Tumbleweed | yes | — |
| Ubuntu 20.04, Debian 11 and older | no | no |

**Updates** arrive the same way as on Windows. The AppImage replaces itself with the new version; the .deb version installs the new package and asks for the administrator password.

**Limitations on Linux:**
- JavaScript rendering, screenshots, speed measurement and the PDF report need a Chromium browser (Chrome, Edge, Yandex Browser, Brave, Vivaldi, Chromium) installed from the vendor's or the distribution's package; Snap versions do not work;
- the tray icon works out of the box on Ubuntu; plain GNOME (Fedora, for example) needs the "AppIndicator and KStatusNotifierItem Support" extension;
- the Pixel Tools sign-in is kept in the keyring (GNOME Keyring or KWallet); without one you sign in again after every restart.

Crawls while the app is closed are started by a systemd timer: this needs a system with systemd (Ubuntu, Debian, Fedora and most others); in window managers such as sway or i3 the session must pass its display to systemd, otherwise the app tells you so when you turn it on. Command line: `pixel-crawler-cli`, installed with the .deb; the AppImage does not include it.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| <kbd>F5</kbd> | Start or resume the crawl |
| <kbd>F8</kbd> | Pause or resume |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> or <kbd>F6</kbd> | Go to the site address |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Search the table or the logs |
| <kbd>Ctrl</kbd>+<kbd>E</kbd> | Export |
| <kbd>Ctrl</kbd>+<kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> / <kbd>4</kbd> | Results, Report, Structure and Logs tabs |
| <kbd>Ctrl</kbd>+<kbd>,</kbd> | Settings |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Copy the URL of the selected row |
| <kbd>Alt</kbd>+<kbd>←</kbd> | Back to the previous URL in details |
| <kbd>Esc</kbd> | Close the details panel |
| <kbd>F1</kbd> | Help |

## Command line

The installer also puts `pixel-crawler-cli.exe` into `%LOCALAPPDATA%\Pixel Crawler` (on Linux, `pixel-crawler-cli` comes with the .deb package). It crawls a site with no window and saves exports, which suits your own scripts and Windows Task Scheduler.

```
pixel-crawler-cli https://example.com --max-pages 500 --export issues=issues.xlsx --export broken=broken.csv
```

| Option | What it does |
|---|---|
| `--mode links\|sitemap\|links-sitemap\|list\|page` | Crawl mode, by links by default; `page` is the given address only |
| `--scope site\|section\|subdomains` | What counts as the site: the domain (default), the section of the address (`example.com/catalog/` and below) or the domain with subdomains |
| `--list file` | URLs for the `list` mode, one per line |
| `--max-pages n`, `--threads n` | Page limit and threads for this crawl |
| `--settings file.json` | Settings from a file instead of the saved ones |
| `--export kind=file` | Export: `results`, `broken`, `broken-images`, `links`, `redirects`, `issues`, `spelling` (CSV or XLSX by extension), `sitemap`, `images-sitemap`. Can repeat |
| `--db file.sqlite` | Keep the crawl database |
| `--lang ru\|en` | Language of exports and messages |
| `--quiet` | Only errors and the summary |

Without `--settings` it takes the site settings from the app, otherwise the base ones. At the end it prints the errors and warnings found. Exit code: 0 — the crawl finished, 1 — an error, 2 — wrong options.

## Where your data lives

Everything stays on your computer.

| What | Where |
|---|---|
| Settings and window position | `%APPDATA%\ru.pixelplus.tools.crawler` |
| Crawls and screenshots | `%LOCALAPPDATA%\ru.pixelplus.tools.crawler\crawls` |
| List of crawls, site settings, schedules | `%LOCALAPPDATA%\ru.pixelplus.tools.crawler\catalog.sqlite` |
| Logs | `%LOCALAPPDATA%\ru.pixelplus.tools.crawler\logs` |

On Linux: settings in `~/.config/ru.pixelplus.tools.crawler`; crawls, the list of crawls and schedules in `~/.local/share/ru.pixelplus.tools.crawler`; logs in `~/.local/state/ru.pixelplus.tools.crawler/logs`.

The app connects only to the sites you crawl, to GitHub to check for updates, and to tools.pixelplus.ru: if you sign in to Pixel Tools, and to send anonymous statistics. The statistics are a random install number, the app version and the operating system, sent at start and once a day; they let us count installs and see how many users have updated. Site addresses, crawl data and your account are not sent; turn it off with "Send anonymous statistics" in Settings → Interface. After you sign in, the session key and the API key of your plan are kept in `account.dat` next to the settings, encrypted by Windows (on Mac and Linux, kept in the keychain or keyring); your password is not stored. Crash reports are kept locally and sent only with your consent. If you turn on "Crawl even when the program is closed", Windows Task Scheduler gets a task named "Pixel Crawler Scheduled"; it is removed when you turn the option off or uninstall the app. On a Mac a file `~/Library/LaunchAgents/ru.pixelplus.tools.crawler.schedule.plist` is created instead, on Linux a systemd timer `~/.config/systemd/user/pixel-crawler-schedule.timer`; they are removed when you turn the option off. On Linux the AppImage also adds a shortcut `~/.local/share/applications/ru.pixelplus.tools.crawler.desktop` with its icon next to it.

## FAQ

**Is it really free?** Yes. No limits on pages or projects, no sign-up. Signing in to Pixel Tools is optional: it shows the plan, balance and limits of the service.

**How many pages can it crawl?** You set the limit in the settings. Results are stored on disk, not in memory, so large sites do not run out of RAM. Tested on a million URLs: the analysis after the crawl takes about 35 seconds, the table scrolls and sorts with no delay.

**Can I close the app in the middle of a crawl?** Yes. The crawl is saved and you can resume it after the next start. To keep it running, minimize the app to the tray.

**How do I audit a JavaScript site?** Turn on rendering in the settings, JS and screenshots section. The app opens pages in a windowless browser and checks what users actually see.

**Can it render with Firefox?** Not yet. The app drives the browser over the Chrome DevTools protocol, which Firefox no longer supports. Any Chromium browser works: Edge, Chrome, Yandex Browser, Brave, Vivaldi.

**How do I crawl a site regularly?** Click the alarm clock button on the site card and choose how often and at what time. The app repeats the latest crawl of the site with its settings and shows a notification with the result. By default crawls run while the app is open or in the tray. To run them while it is closed too, tick the option in the same window.

**How is link score calculated?** It is PageRank over internal links: each page splits its weight between the pages it links to, and this repeats until the values settle. 50 is the site's average page, 100 the strongest. If all pages link to each other, they all get 50. More in the app's help (F1).

**How are near duplicates found?** Page text is split into runs of three words and a SimHash fingerprint is computed from them. Pages are near duplicates if the fingerprints differ in 3 bits of 64 or fewer.

**Spelling flags a word that is correct.** Add it to the ignore list in Settings → SEO → Exception words. Capitalized words and abbreviations are not checked.

**Found a bug or have an idea?** [Open an issue](https://github.com/ak-alz/pixel-crauler/issues/new) and mention the app version: it is in Settings → About.

---

Third-party components and their licenses, including the spelling dictionaries, are listed in [docs/third-party.md](docs/third-party.md).

<div align="center">
<sub>Made by <a href="https://tools.pixelplus.ru">Pixel Tools</a></sub>
</div>
