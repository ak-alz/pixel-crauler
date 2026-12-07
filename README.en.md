<div align="center">

# Pixel Crawler

**A free desktop app for technical SEO audits on Windows**

[![Latest release](https://img.shields.io/github/v/release/ak-alz/pixel-crauler?label=release&color=3d8b1a)](https://github.com/ak-alz/pixel-crauler/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ak-alz/pixel-crauler/total?label=downloads&color=3d8b1a)](https://github.com/ak-alz/pixel-crauler/releases)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
![English and Russian](https://img.shields.io/badge/language-en%20%7C%20ru-e32d35)

[**Download**](https://github.com/ak-alz/pixel-crauler/releases/latest) · [What's new](https://github.com/ak-alz/pixel-crauler/releases) · [Report a problem](https://github.com/ak-alz/pixel-crauler/issues) · [Русский](README.md)

![Crawl results and SEO report](docs/screenshots/en-main.png)

</div>

Pixel Crawler crawls a website the way a search engine bot does and shows what holds it back: broken links, redirects, duplicates, meta tag errors, pages missing from the sitemap, slow pages and more. It is free, needs no sign-up and has no page limit.

## Contents

- [Features](#features)
- [Crawl modes](#crawl-modes)
- [SEO checks](#seo-checks)
- [Screenshots](#screenshots)
- [Install and update](#install-and-update)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Where your data lives](#where-your-data-lives)
- [FAQ](#faq)

## Features

### Crawling
- **Four modes:** by links, by sitemap, links and sitemap together, or a URL list.
- **Multithreaded**, with a delay between requests and limits on depth, page count and time.
- **Search engine rules:** robots.txt including Yandex Clean-param, meta robots, X-Robots-Tag, canonical, nofollow and `<base>`.
- **Pause, stop and resume**, even after the app is closed.
- **JavaScript rendering and page screenshots** through Microsoft Edge or Google Chrome, with no browser window.
- **Custom User-Agent, proxy list and HTTP Basic auth** for closed and staging sites.

### Results
- **31 columns per URL:** status code, indexability, title, description, headings, text volume, depth, links, size, response and load time.
- **Page details:** inlinks and outlinks with anchors, the redirect chain, found issues, a screenshot.
- **A report next to the table:** crawl statistics and 93 SEO checks. Click a report line to filter the matching URLs.
- **Search, filters and column picker.** The table is paged, so tens of thousands of URLs open with no lag.

### Exports
- Results to **CSV** and **XLSX**.
- Ready reports: **broken links**, **all internal links**, **redirects**, **SEO issues**.
- **sitemap.xml** generation, split into files.

### Convenience
- **Per-site settings.** Change the settings of a past crawl and start again at once.
- **Light and dark themes**, or follow Windows.
- **Runs in the background:** the window goes to the tray while the crawl continues.
- **The window opens where you left it**, on the same monitor and at the same size.
- **One-click updates:** the app tells you about a new version and installs it.
- **Keyboard shortcuts** for all the main actions.
- **English and Russian interface.**

## Crawl modes

| Mode | What it does | Use it for |
|---|---|---|
| **By links** | Follows links from the start page, like a search engine bot | A full site audit |
| **By sitemap** | Checks only the sitemap URLs. Finds the sitemap in robots.txt or at `/sitemap.xml`. Supports sitemap indexes, `.xml.gz` and text sitemaps | A quick sitemap check, large sites |
| **Links + sitemap** | Crawls links, then checks sitemap pages that no link points to | Finding orphan pages |
| **URL list** | Checks the URLs from a list: paste it or load TXT or CSV | Re-checks after fixes, spot audits |

## SEO checks

93 checks in 13 groups. Each is marked as an error, a warning or information.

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
| Content | 5 | No text, few characters or words, duplicate content, low text/HTML ratio |
| Images | 13 | Broken, redirected, over HTTP, missing alt, large, non-optimal format, no width and height, no lazy loading, duplicates |
| Links | 12 | Broken internal and external links, links to redirects and non-canonical pages, pages without inlinks, deep pages |
| Performance | 3 | Large pages, slow server response, slow load |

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

1. Open the [latest release](https://github.com/ak-alz/pixel-crauler/releases/latest) and download `Pixel.Crawler_X.Y.Z_x64-setup.exe`.
2. Run the installer. No administrator rights needed: the app installs into your user profile.

**Updates.** The app looks for new versions at start and every 6 hours. When one is out, the header shows "Update to …": it shows what is new, downloads the installer, verifies its signature and restarts the app. To check by hand, open the settings, Interface section.

**Requirements:**
- Windows 10 or 11, 64-bit;
- Microsoft Edge WebView2, already part of Windows 11 and an up-to-date Windows 10;
- Microsoft Edge or Google Chrome, only for JavaScript rendering.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| <kbd>F5</kbd> | Start or resume the crawl |
| <kbd>F8</kbd> | Pause or resume |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> or <kbd>F6</kbd> | Go to the site address |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Search the table or the logs |
| <kbd>Ctrl</kbd>+<kbd>E</kbd> | Export |
| <kbd>Ctrl</kbd>+<kbd>1</kbd> / <kbd>2</kbd> / <kbd>3</kbd> | Results, Report and Logs tabs |
| <kbd>Ctrl</kbd>+<kbd>,</kbd> | Settings |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Copy the URL of the selected row |
| <kbd>Alt</kbd>+<kbd>←</kbd> | Back to the previous URL in details |
| <kbd>Esc</kbd> | Close the details panel |
| <kbd>F1</kbd> | List of shortcuts |

## Where your data lives

Everything stays on your computer.

| What | Where |
|---|---|
| Settings and window position | `%APPDATA%\ru.pixelplus.tools.crawler` |
| Crawls and screenshots | `%LOCALAPPDATA%\ru.pixelplus.tools.crawler\crawls` |
| Logs | `%LOCALAPPDATA%\ru.pixelplus.tools.crawler\logs` |

The app connects only to the sites you crawl and to GitHub to check for updates. Crash reports are kept locally and sent only with your consent.

## FAQ

**Is it really free?** Yes. No limits on pages or projects, no sign-up.

**How many pages can it crawl?** You set the limit in the settings. Results are stored on disk, not in memory, so large sites do not run out of RAM.

**Can I close the app in the middle of a crawl?** Yes. The crawl is saved and you can resume it after the next start. To keep it running, minimize the app to the tray.

**How do I audit a JavaScript site?** Turn on rendering in the settings, JS and screenshots section. The app opens pages in a windowless Edge or Chrome and checks what users actually see.

**Found a bug or have an idea?** [Open an issue](https://github.com/ak-alz/pixel-crauler/issues/new) and mention the app version: it is in the settings, Interface section.

---

<div align="center">
<sub>Made by <a href="https://tools.pixelplus.ru">Pixel Tools</a></sub>
</div>
